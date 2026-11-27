# Compass Real Estate Agent Scraper

Collects real estate agent contact data from Compass agent listing pages and exports it to Excel: agent name, office phone, mobile phone, email and profile link, organised by city, state and county.

## What it does

- Reads region listing URLs from `linksforcompass.xlsx` (column: `links`)
- Walks every page of each region's agent results
- Extracts each agent card: name, office phone, mobile phone, email and profile URL
- Builds a region index (city, state, county) alongside the agent data
- Exports the results to Excel (`Finall Agents.xlsx`, plus `states.xlsx` for the region index)

## Tech stack

- Python 3
- requests and BeautifulSoup for fetching and parsing
- pandas and openpyxl for Excel input and output

## Requirements

- Python 3.8+
- An input file named `linksforcompass.xlsx` with a `links` column of Compass agent listing URLs

## Setup

1. Install dependencies:

   ```
   pip install requests beautifulsoup4 pandas openpyxl
   ```

2. Put `linksforcompass.xlsx` in the same folder as `compass.py`.

3. Run it:

   ```
   python compass.py
   ```

## Usage

The script prints progress per agent and per region as it runs. Finished data is written to `Finall Agents.xlsx` in the same folder.

## Tests

No automated tests. Output was verified by comparing sampled rows with the live listing pages.

## Notes

The site's markup can change, so the CSS selectors in `compass.py` may need refreshing before a new run. Keep request rates modest; the script already pauses between requests.
