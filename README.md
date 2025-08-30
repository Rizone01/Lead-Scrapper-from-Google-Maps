# Google Maps Scraper (No API)

## Overview
This project is an automated workflow for scraping business leads (such as emails and websites) from Google Maps search results, without using the official Google Maps API. It is implemented as an n8n workflow and is designed to extract, filter, and store contact information for businesses in a Google Sheet.

## Features
- Scrapes Google Maps search results for a given query (e.g., "calgary dentists").
- Extracts website URLs and email addresses from the results.
- Filters out unwanted domains (e.g., Google-owned domains, tracking pixels, etc.).
- Removes duplicate entries.
- Stores the results in a Google Sheet for easy access and management.
- Batch processing and rate limiting to avoid blocking or throttling.

## Workflow Steps
1. **Manual Trigger**: Start the workflow manually in n8n.
2. **HTTP Request**: Fetch Google Maps search results for the specified query.
3. **Extract URLs**: Use JavaScript code to extract website URLs from the response.
4. **Filter**: Remove unwanted domains and URLs using a set of conditions.
5. **Remove Duplicates**: Ensure only unique websites are processed.
6. **Limit**: Optionally limit the number of items processed in each batch.
7. **Loop Over Items**: Process each website URL individually, with rate limiting and redirects handled.
8. **HTTP Request1**: Fetch each website for further data extraction.
9. **Wait**: Add delays between requests to avoid rate limits.
10. **Extract Emails**: Use JavaScript code to extract email addresses from website content.
11. **Filter1**: Ensure only items with emails are processed further.
12. **Split Out**: Split out individual emails for processing.
13. **Remove Duplicates1**: Ensure only unique emails are stored.
14. **Google Sheets**: Append the emails to a specified Google Sheet.

## Requirements
- [n8n](https://n8n.io/) installed and configured.
- Google Sheets account and OAuth2 credentials set up in n8n.
- Access to the workflow file: `Google_Maps_Scraper_No_API.json`.

## Setup Instructions
1. **Import Workflow**: In n8n, import the `Google_Maps_Scraper_No_API.json` file.
2. **Configure Credentials**: Set up Google Sheets OAuth2 credentials in n8n and link them to the workflow.
3. **Edit Search Query**: Change the search query URL in the first HTTP Request node to target your desired business/location.
4. **Run Workflow**: Trigger the workflow manually to start scraping.
5. **Access Results**: Find the scraped emails in your specified Google Sheet (see workflow for sheet details).

## Customization
- **Search Query**: Modify the URL in the first HTTP Request node to change the target search (e.g., different city or business type).
- **Filters**: Adjust the filter node conditions to include/exclude specific domains or keywords.
- **Batch Size/Rate Limiting**: Change the batch size and wait times to optimize for your needs and avoid rate limits.

## Output
- Results are stored in a Google Sheet, with each row containing a unique email address scraped from the target websites.
- Example Google Sheet: [Free Lead Scraper](https://docs.google.com/spreadsheets/d/1pm1NhQpLg70Ya6FU80bRk6amaIRopaVFqI4v7KpbF7A/edit?usp=drivesdk)

## Disclaimer
- This workflow is for educational and lead generation purposes only. Scraping websites may violate their terms of service; use responsibly and respect privacy and legal requirements.

## License
MIT
