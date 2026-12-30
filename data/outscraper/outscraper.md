## Overview

Outscraper extracts business data from public sources such as Google Maps, finds company emails and contacts, and offers a searchable business catalog. It is available through a web dashboard, an API and an official MCP server.

## Features

- Google Maps places and reviews extraction
- Emails and contacts lookup by company domain
- Email address validation
- Business catalog search
- Export to CSV, Excel or JSON
- API and MCP access

## MCP setup

- Hosted: connect to `https://api.outscraper.com/mcp` (Streamable HTTP, OAuth)
- Local: run `npx -y outscraper-mcp` with `OUTSCRAPER_API_KEY` set (Node.js 20 or newer)

## Pricing

An Outscraper account is required. Services are pay-as-you-go, and many have a free usage tier. For example, the Google Maps scraper is free for the first 500 businesses per 30 days, then $3 per 1,000.

## Links

- Website: <https://outscraper.com/>
- Node.js bridge for the hosted MCP server (source): <https://github.com/outscraper/outscraper-mcp-server>
- Setup guide: <https://mcp.outscraper.com/>
- Pricing: <https://outscraper.com/pricing/>
