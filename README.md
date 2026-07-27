# Simon Parse API

AI-powered web data extraction. Pass a URL, get structured JSON.

## Features

- Extract structured data from any webpage
- AI-powered content parsing using advanced language models
- Simple REST API - just POST a URL
- No CSS selectors, no regex, no XPath needed
- Free tier available: 100 requests/day

## Quick Start

\`\`\`bash
curl -X POST https://simon-parse.vercel.app/extract \
  -H "Content-Type: application/json" \
  -d '{"url": "https://news.ycombinator.com"}'
\`\`\`

## Pricing

- **Free**: 100 requests/day
- **Pro**: $9 for 10,000 requests/day with license key via Gumroad

[Try it live](https://simon-parse.vercel.app) | [Buy Pro](https://simonhq.gumroad.com/l/gvhxgo)
