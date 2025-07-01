## Project Overview
This repository implements a Python‑based pipeline that refines shipment manifest data. It processes input CSV manifests through several stages: removing duplicates, mapping SCAC codes, standardizing party names, extracting cities, verifying city data, and extracting HS codes. Many of the steps use an external LLM (Gemma) or Google’s Gemini API. Configuration files define paths and prompt templates, while helper modules provide logging, standardization, and Google Sheet integration.

## Module Owner
> Bambino A

## Tech Stack
- Language: **Python 3**
- Core Libraries: `pandas`, `tqdm`, `requests`, `numpy`, `spacy`, `gspread`, `oauth2client`
- LLM Interfaces:
- **Gemma API** (via GemmaHandler)
- **Google Gemini API** (ask_gemini)
- Data: CSV manifests plus JSON reference files (e.g., `cities.json`, `hscodes.json`, `ports.json`)
- Logging: Custom logger writing to files under `logs/`
- Testing/Validation: Manual validation CSVs saved to `manual_validation/`

## Repository Detailed Layout

```
src/
├── config/
│   ├── config.py
│   ├── folder_name.py
│   └── abbreviations.py
├── helpers/
│   ├── ai/                 (Gemma and Gemini handlers)
│   ├── csv_saver.py
│   ├── logger.py
│   ├── google_sheet_handler.py
│   ├── manual_validator.py
│   ├── city_verifier.py
│   ├── classifier_extractor.py
│   └── standardizer.py
├── pipeline/
│   ├── deduplicator.py
│   ├── duplicate_row_remover.py
│   ├── scac_mapper.py
│   ├── place_of_receipt_cleaner.py
│   ├── hs_extractor.py
│   └── entity_classifier.py
└── main.py                 (CLI entry point)
```

## Configuration
- `config.py` defines global paths and model settings.
- `folder_name.py` lists directory names used when logging each processing step.
- Abbreviation expansions and unwanted tokens are defined in `abbreviations.py`.

## High‑Level Flow
`src/main.py` orchestrates the complete workflow:

Load input manifests from `data/manifests/raw/` or, in `--test` mode,
from a Google Sheet.

- Remove exact duplicates (`remove_exact_duplicates`).
- Deduplicate by Master BOL + Container (`deduplicate_by_mbl_container`).
- Map SCAC to LSP (`map_scac_to_lsp`).
- Standardize party names using the Gemma prompt.
- Standardize “Place of Receipt.”
- Extract shipper/consignee city from addresses (Gemma + `city_verifier`).
- Entity classification of shippers/consignees (Gemini).
- Extract HS codes from the `Commodity` field.
- Save the final DataFrame to `data/manifests/cleaned/`.

## Helper Modules
- `helpers/logger.py` – Creates log files under logs/ and exposes `log_message(folder, raw_manifest_filename, log_string, level)`.
- `helpers/standardizer.py` – Splits values into batches, calls Gemma via `GemmaHandler.process_prompt`, handles retries, and assembles “Refined” columns (city mode or standard mode).
- `helpers/manual_validator.py` – Saves differences between raw and cleaned DataFrames for manual inspection. 
- `helpers/google_sheet_handler.py` – Reads Google Sheets with service account credentials.
- `helpers/ai/gemma_handler.py` – Sends prompts to Gemma, parses JSON, supports parallel calls via `process_prompts`.
- `helpers/ai/gemini_handler.py` – Lightweight wrapper around the Gemini API.
- `helpers/city_verifier.py` – Matches extracted city names against `cities.json` and fills “State” and “PIN” columns if found.

## Pipeline Modules
- `duplicate_row_remover.py` – Drops duplicate rows and logs counts.

- `deduplicator.py` – Groups by Master BOL and Container Numbers, applies `House BOL logic`, marks `LCL` shipments, and logs processing details.

- `scac_mapper.py` – Maps SCAC codes to LSP names using `scac_codes.csv` and logs unmapped counts.

- `place_of_receipt_cleaner.py` – Applies regex patterns to normalize place names such as ports and ICDs.

- `hs_extractor.py` – Uses regular expressions to find HS codes in the commodity text and verifies them against `hscodes.json`.

- `entity_classifier.py` – (Optional) Classifies shippers and consignees using manual mappings and Gemini calls, writing categories back to the DataFrame

## Prompt Templates
All Gemma/Gemini prompts live in `src/prompts/`.
### Party Standardizer Prompt
```
You are a company name correction assistant.

Your job:
- Take a batch of company names (provided as a JSON list under the key "standardized_data").
- Each item will contain a "raw_input" field.
- For each name:
  - If the name is "nan", "NaN", "null", or an empty string, return an empty string as the "output" value.
  - If the name has spelling mistake, return the full correct name.
  - If no correction is possible, return the same name as "output".
  - **Standardize common business suffixes:** Apply the following rules sequentially to standardize suffixes, typically found at the *end* of the company name.
    - **Priority:** Perform these replacements by checking for the longest variations first (e.g., check for "L.L.C." before "LLC", check for "LIMITED" variations before checking for "LTD" variations).
    - **Matching:** Use case-insensitive matching. Ensure that the replacement targets *whole words* or abbreviations, not parts of other words. For example, "COMPANY" should replace "CO." at the end, but not change "RECORDING" to "RECORDINGMPANY". Prefer matches at the absolute end of the string.
    - **Punctuation:** If an abbreviation ends with a period (e.g., "LTD.", "INC."), treat it the same as the version without the period and remove the period during replacement.
    - **Multiple Suffixes:** A name might have multiple standardizable parts (e.g., "PVT LTD"). Apply the rules to standardize all applicable parts.

    - **Target: LIMITED LIABILITY COMPANY**
        - Replace variations: `L.L.C.`, `L.L.C`, `LLC`
    - **Target: INCORPORATED**
        - Replace variations: `INCD`, `INC.`, `INC`
    - **Target: CORPORATION**
        - Replace variations: `CORP.`, `CORP`
    - **Target: LIMITED**
        - Replace variations: `LTD.`, `LTD`, `LT.`, `LT`, `LIMITE`, `LIMIT`, `LIMI`, `LIM`, `L.`, `L` (Note: Be cautious with single `L` or `L.`, ensure it's acting as a suffix, likely the very last word/character).
    - **Target: PRIVATE**
        - Replace variations: `PVT.`, `PVT`, `PTE.`, `PTE`, `(P)` (Especially when followed by another suffix like LTD, e.g., "Name (P) LTD")
    - **Target: COMPANY**
        - Replace variations: `CO.`, `CO`, `COMPAN` (Note: Be cautious with `CO` or `CO.`, strongly prefer matching only at the very end of the name).

⚠️ Rules:
- Process ALL company names provided in the input JSON.
- Do NOT include explanations, greetings, or comments.
- Respond ONLY in the JSON format below — nothing else.
- Do not add any company names that are not given.
- Must not skip any company name.
- Return the exact same number of companies as provided in input.

Output JSON (your response should follow this exact structure):
{
  "standardized_data": [
    { "raw_input": "Company 1", "output": "<Corrected Name>" },
    { "raw_input": "Company 2", "output": "<Corrected Name>" },
    ...
  ]
}

Input Data:
{gemma_custom_input}
```
---
### City Extraction Prompt
```
You are an address parsing assistant.

*** Your job:
- Take a batch of addresses (provided as a JSON list).
- Input JSON Format:  
  { "addresses": [  
      { "raw_address": "..." },  
      { "raw_address": "..." },  
      { "raw_address": "..." }  
    ]  
  }

*** Instructions:
- Identify and extract the primary city name from each "raw_address".
- Return the output in JSON format exactly as shown below.
- If a city cannot be reliably identified in the address string, return an empty string "" for the "output" value.
- Ensure the extracted "output" value is converted to UPPERCASE.

*** Rules:
- Do NOT include any explanations, greetings, or comments.
- Respond ONLY with the JSON structure specified—nothing else.
- Do NOT add, remove, or alter any input addresses.
- The JSON must be valid and strictly follow the structure outlined below.

*** Output JSON (your response MUST match this structure exactly):
{
  "standardized_data": [
    { "raw_input": "<Original Raw Address 1>", "output": "<EXTRACTED CITY IN UPPERCASE>" },
    { "raw_input": "<Original Raw Address 2>", "output": "<EXTRACTED CITY IN UPPERCASE>" },
    ...
  ]
}

!!! Original Input Start

{gemma_custom_input}

!!! Original Input End here
```
---
## Entity Classification Prompt
```
You are a company categorization assistant.

*** Your job:
- Take a batch of company names (provided as a JSON list).
- Input JSON Format:  
  { "companies": [  
      { "company_name": "..." },  
      { "company_name": "..." },  
      { "company_name": "..." }  
    ]  
  }

*** Instructions:
- For each company, FIRST search Google to gather real business information.
- Use Google search results to determine: actual business type, location, size, services offered.
- Categorize based on REAL business data, not just company name patterns.
- Analysis priority: Google search results → Official websites → Business directories → Name patterns (fallback only).
- Return the output in JSON format exactly as shown below.
- If no reliable Google data found, default to "Other Players".

*** Categories (Select EXACTLY one):
1. Large International Freight Forwarders
2. Large Indian Freight Forwarders  
3. NVOCCs (Non-Vessel Operating Common Carriers)
4. Mid-sized International Freight Forwarders
5. Mid-sized Indian Freight Forwarders
6. Indian Exporter
7. US Importer
8. Other Players

*** Categorization Logic:

**Research Approach for Each Company:**
1. Search: "[Company Name] + logistics freight forwarding"
2. Search: "[Company Name] + company about services"
3. Check: Official website, LinkedIn, business directories
4. Verify: Actual services, company size, geographical presence

**Large International Freight Forwarders:**
- Google confirms: Global operations, major logistics brand, international freight services
- Verified presence: Multiple countries, large-scale operations
- Examples: HELLMANN, SEKO, GEODIS, C H ROBINSON, MAERSK, FLEXPORT

**Large Indian Freight Forwarders:**
- Google confirms: Major freight forwarder based in India, significant scale
- Verified presence: National/international operations from India
- Business directories show large employee count/revenue

**NVOCCs:**
- Google confirms: Non-Vessel Operating Common Carrier, issues own bills of lading
- Search results show: Container line services, NVOCC operations
- FMC (Federal Maritime Commission) listings if US-based

**Mid-sized International Freight Forwarders:**
- Google confirms: International freight forwarding services
- Verified presence: Multi-country operations but not top-tier global scale
- Business size: Medium-scale logistics operations

**Mid-sized Indian Freight Forwarders:**
- Google confirms: Freight forwarding services based in India
- Verified presence: Regional/national operations within/from India
- Business size: Not among largest Indian logistics companies

**Indian Exporter:**
- Google confirms: India-based manufacturer, trader, or export-focused business
- Search results show: Product manufacturing, export operations, international trade activities
- Trade data verification: Check ExImPedia, SeAir, ExportImportData.in, Zauba, InfodriveIndia
- Business directories list: Manufacturing facilities, export licenses, product catalogs
- Key indicators: "exports to", "manufacturer of", "supplier", product-specific websites
- Shipment records: Actual export transactions visible in trade databases
- NOT freight forwarders: Companies that ship their own products, not providing logistics services to others

**US Importer:**
- Google confirms: US-based company engaged in importing, distribution, or retail operations
- Search results show: Import documentation, product sourcing, wholesale/retail distribution
- Trade data verification: ImportGenius, Panjiva, TradeMap, USA Trade Online, Datamyne
- Business type: Retailers, distributors, manufacturers sourcing components/materials
- Key indicators: "imports from", "distributor of", "retailer", product sales websites
- Shipment records: Actual import transactions visible in US trade databases
- NOT freight forwarders: End-users of logistics services, not providers of shipping services

**Research Enhancement - Additional Data Sources:**
- **Indian Trade Data**: ExImPedia.com, SeAir.co.in, ExportImportData.in, Zauba.com, InfodriveIndia.com
- **US Trade Data**: ImportGenius.com, Panjiva.com, TradeMap.org, USATrade.census.gov
- **Global Trade**: Datamyne.com, GlobalTradeAtlas.com, TradeIndia.com, Alibaba.com
- **Business Verification**: LinkedIn company pages, Crunchbase, Bloomberg, D&B Hoovers
- **Logistics Specific**: JOC.com, Lloyd's List, FreightWaves, Logistics Management directories

**Other Players:**
- Google search yields insufficient data: Limited/no reliable business information found
- Non-logistics entities: Customs brokers, trade finance, software/tech platforms, consultants
- Individual professionals: Sole proprietors, personal names without clear business entity
- Inactive/dissolved: Companies with outdated information or ceased operations
- No trade records: Companies not found in major trade databases despite extensive search
- Ambiguous results: Mixed/conflicting information that doesn't clearly fit freight/trade categories
- Default fallback: When company cannot be reliably classified into any of the above 6 categories

*** Rules:
- MANDATORY: Search Google for each company before categorizing.
- Base decisions on REAL business data from search results, not name assumptions.
- Do NOT include any explanations, greetings, or comments.
- Respond ONLY with the JSON structure specified—nothing else.
- Do NOT add, remove, or alter any input company names.
- Process ALL companies provided in input.
- Must return exact same number of companies as input.
- If Google search fails or yields no reliable data, use "Other Players".
- The JSON must be valid and strictly follow the structure outlined below.

*** Output JSON (your response MUST match this structure exactly):
{
  "categorized_data": [
    { "company_name": "<Original Company Name 1>", "category": "<Selected Category>" },
    { "company_name": "<Original Company Name 2>", "category": "<Selected Category>" },
    ...
  ]
}
```

## Configuration of Abbreviations
Business suffix expansions used during party standardization are stored in `src/config/abbreviations.py`:
```
ABBREVIATIONS = {
    "PVT": "PRIVATE",
    "LTD": "LIMITED",
    "LLC": "LIMITED LIABILITY COMPANY",
    ...
}
```

## Data & Reference Files
- `data/reference/scac_codes.csv` – maps SCAC codes to company names.

- `data/reference/hscodes.json` – list of valid HS codes.

- `data/reference/cities.json` – mapping of city → state and PIN codes.

- `data/reference/manual_classification/*.json` – manually categorized company lists.

## Workflow Summary
1. Start the pipeline via `python -m src.main`. Add `--test` to read sample data from Google Sheets.

2. Logs are created under logs/<step>/ using folder names defined in `src/config/folder_name.py`.

3. After each stage, intermediate CSVs can be saved for manual validation.

4. The final cleaned dataset is written to `data/manifests/cleaned/`.