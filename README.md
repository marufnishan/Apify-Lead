# Lead Generation SaaS (Frontend)

## 🚀 Setup

1. Download project
2. Open `index.html` in browser

## 🔗 Backend

Connected to:
https://n8n.srv1300653.hstgr.cloud/webhook/lead-gen

The UI now supports **dynamic workflow config** and sends:

- `locationQuery` (single string)
- `searchStringsArray` (array)
- `maxLeads`
- `enrichEmail`, `enrichPhone`
- `workflowConfig.apify` (token, actor, language, includeWebResults, maxCrawledPlacesPerSearch)
- `workflowConfig.enrichment.numLookupApiKey`
- `workflowConfig.googleSheets.documentId`, `workflowConfig.googleSheets.sheetName`

## 🧪 Example Input

* Location: Ontario, Canada
* Keywords: HVAC contractor, plumber
* Max Leads: 5

## ⚠️ Notes

* Make sure your n8n webhook is active
* Ensure CORS is enabled if hosted externally

## 🧩 n8n Dynamic Mapping (important)

Replace hardcoded values in your workflow with expressions from webhook input:

- **Apify Request URL**
  - `https://api.apify.com/v2/acts/{{ $json.workflowConfig?.apify?.actor || 'compass~google-maps-extractor' }}/run-sync-get-dataset-items?token={{ $json.workflowConfig?.apify?.token }}`
- **Apify Body**
  - `locationQuery: $json.locationQuery[0]`
  - `searchStringsArray: $json.searchStringsArray`
  - `maximumLeadsEnrichmentRecords: $json.maxLeads`
  - `language: $json.workflowConfig?.apify?.language || 'en'`
  - `includeWebResults: $json.workflowConfig?.apify?.includeWebResults ?? true`
  - `maxCrawledPlacesPerSearch: $json.workflowConfig?.apify?.maxCrawledPlacesPerSearch || 1`
- **NumLookup Header**
  - `apikey: {{ $json.workflowConfig?.enrichment?.numLookupApiKey }}`
- **Google Sheets documentId/sheetName**
  - `documentId: {{ $json.workflowConfig?.googleSheets?.documentId }}`
  - `sheetName: {{ $json.workflowConfig?.googleSheets?.sheetName }}`

Tip: In `Validate & Normalize Input`, keep fallback defaults if any field is missing.

## 🔥 Future Upgrades

* Add authentication
* Add dashboard history
* Add CSV upload
* Add user credits system
