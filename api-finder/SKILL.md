---
name: api-finder
description: Find the right public API for your data or service need. When user asks "what API can I use for X" or "find an API that does Y", search the public-apis repository and return matching APIs with full details (auth type, HTTPS support, rate limits, documentation). Use this skill whenever the user is building something and needs an external data source, webhook service, or third-party integration — even if they don't explicitly ask for "an API", they probably need one. Include both keyword matching and relevance ranking so they see the best options first.
compatibility: curl, jq, Python (requests), internet access
---

## What This Skill Does

Searches the public-apis GitHub repository (https://github.com/public-apis/public-apis) to find APIs matching the user's need. Returns structured data in a table with:
- API name
- Category
- Description
- Authentication type (API Key, OAuth, None, etc.)
- HTTPS support (Yes/No)
- Rate limits (if available)
- Link to documentation
- Relevance score

## How to Use This Skill

When the user asks something like:
- "What API can I use to get weather data?"
- "I need to integrate email sending"
- "Find me a geocoding API"
- "What's available for real-time sports scores?"

Follow this process:

### Step 1: Fetch the public-apis data

Use curl to fetch both sources:

1. **JSON entries** from the public-apis GitHub repo:
   ```bash
   curl -s https://raw.githubusercontent.com/public-apis/public-apis/master/entries.json | head -200
   ```

2. **README markdown** for category structure:
   ```bash
   curl -s https://raw.githubusercontent.com/public-apis/public-apis/master/README.md | head -500
   ```

If direct fetch fails, scrape via GitHub API:
```bash
curl -s https://api.github.com/repos/public-apis/public-apis/contents/entries.json \
  -H "Accept: application/vnd.github.v3.raw"
```

### Step 2: Parse and Search

Parse the JSON/README to extract:
- API name
- Category (Weather, Email, Maps, Sports, etc.)
- Description
- Auth type
- HTTPS support
- Rate limit info
- Documentation URL

Search by:
1. **Exact keyword match** in description/name (highest priority)
2. **Fuzzy match** for typos or partial names
3. **Category match** if keyword search yields few results

### Step 3: Rank by Relevance

Score each result:
- Exact name match: +10
- Description keyword match: +5
- Category match: +3
- HTTPS support: +2
- No auth required: +2
- Popular/well-known API: +1

Sort by score descending.

### Step 4: Return Results in Table Format

**ALWAYS use this exact table structure:**

| Rank | API Name | Category | Description | Auth | HTTPS | Rate Limit | Docs |
|------|----------|----------|-------------|------|-------|-----------|------|
| 1 | [Name](URL) | Category | Brief desc | Auth Type | Yes/No | Info | [Link](URL) |

If no rate limit info available, write "Check docs" in Rate Limit column.

For each result, include a one-liner below the table explaining why it ranked high:
> **#1 - API Name**: Matches "weather" keyword, has free tier, no API key required.

### Step 5: Provide Integration Hints

Below the table, for top 3 results, add:

```
## Quick Start

### API Name
- **Endpoint**: Base URL for API
- **Example Request**: One-liner curl example
- **Example Response**: Sample JSON
- **SDK**: Any official libraries (Python, JS, etc.)
```

## Edge Cases

**No results found**: Suggest related APIs from adjacent categories or broader terms.

**Ambiguous query** ("I need an API"): Ask user to clarify what data/service they need.

**Many results** (20+): Return top 10 by relevance, note there are more available.

**Dead links**: If documentation URL 404s, mark with ⚠️ and suggest checking GitHub repo directly.

## Examples

**Input**: "Find an API for stock market data"
**Output**:
| Rank | API Name | Category | Description | Auth | HTTPS | Rate Limit | Docs |
|------|----------|----------|-------------|------|-------|-----------|------|
| 1 | [Alpha Vantage](https://www.alphavantage.co) | Finance | Real-time & historical stock data | API Key | Yes | 5 req/min free | [Docs](https://www.alphavantage.co/documentation/) |
| 2 | [IEX Cloud](https://iexcloud.io) | Finance | Stock prices, company data, news | API Key | Yes | Varies by plan | [Docs](https://iexcloud.io/docs/) |

> **#1 - Alpha Vantage**: Free tier available, no credit card required, fast response times.

---

**Input**: "I want to send emails from my app"
**Output**:
| Rank | API Name | Category | Description | Auth | HTTPS | Rate Limit | Docs |
|------|----------|----------|-------------|------|-------|-----------|------|
| 1 | [SendGrid](https://sendgrid.com) | Email | Email delivery service | API Key | Yes | 100 emails/day free | [Docs](https://docs.sendgrid.com/) |
| 2 | [Mailgun](https://mailgun.com) | Email | Email validation & sending | API Key | Yes | 1000 req/month free | [Docs](https://documentation.mailgun.com/) |
| 3 | [AWS SES](https://aws.amazon.com/ses) | Email | Email sending via AWS | AWS Keys | Yes | 62000 msgs/day free | [Docs](https://docs.aws.amazon.com/ses/) |

> **#1 - SendGrid**: Best docs, largest free tier, works with any language.
