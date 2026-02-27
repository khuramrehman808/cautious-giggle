# n8n Workflow: Find Businesses Without Website (with Email or WhatsApp)

This repo includes a ready-to-import n8n workflow JSON:

- `workflow_n8n_no_website_leads.json`

## What it does
Given a command like:

`hotels in aspen us`

the workflow will:
1. Parse business type + location.
2. Geocode location with **Nominatim** (OpenStreetMap, free).
3. Search businesses via **Overpass API** (OpenStreetMap, free).
4. Return only businesses that:
   - do **not** have a website
   - and have at least an **email** or **WhatsApp/phone** contact.

## n8n setup
1. Import `workflow_n8n_no_website_leads.json` into n8n.
2. Activate workflow.
3. Call the webhook endpoint:
   - `POST /webhook/lead-no-website`
   - JSON body example:
     ```json
     {
       "command": "hotels in aspen us"
     }
     ```

## Output shape
Response JSON contains:
- `query`
- `location`
- `total_found_raw`
- `total_without_website_with_contact`
- `leads[]` with fields like:
  - `name`
  - `email`
  - `whatsapp`
  - `phone`
  - `address`
  - `osm_id`
  - `lat`, `lon`

## Notes
- This is nearly zero cost because it uses public OSM endpoints.
- Data quality depends on what businesses have published in OpenStreetMap.
- For higher accuracy/volume, use paid map/provider APIs later.
