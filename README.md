[Firmenabc At Scraper](https://apify.com/santamaria-automations/firmenabc-at-scraper?fpr=data)

Scrape company data from [FirmenABC.at](https://www.firmenabc.at), Austria's leading business directory with 800,000+ companies across all 9 Austrian states.

## What data can you extract?

- **Company name** and description
- **Contact details**: phone, fax, email, website
- **Full address**: street, postal code, city
- **GPS coordinates**: latitude and longitude
- **Logo** URL
- **Categories** and industry classification
- **Opening hours**
- **Ratings** and review counts
- **Employee count**

## Use with AI Agents (MCP)

Connect this actor to any MCP-compatible AI client — Claude Desktop, Claude.ai, Cursor, VS Code, LangChain, LlamaIndex, or custom agents.

**Apify MCP server URL:**

```
https://mcp.apify.com?tools=santamaria-automations/firmenabc-at-scraper
```

**Example prompt once connected:**

> "Use `firmenabc-at-scraper` to scrape company data from firmenabc at. Return results as a table."

Clients that support dynamic tool discovery (Claude.ai, VS Code) will receive the full input schema automatically via `add-actor`.

## How to use

### Option 1: Provide listing URLs (recommended)

Browse [firmenabc.at](https://www.firmenabc.at) and find the category/location page you want to scrape. Copy the URL and paste it into the `searchUrls` field.

**Examples:**

- Software companies in Wien: `https://www.firmenabc.at/firmen/w/software-it-edv-internet_CXW`
- All companies in Burgenland: `https://www.firmenabc.at/firmen/bgld`
- Restaurants in Steiermark: `https://www.firmenabc.at/firmen/stmk/restaurant_CJg`

### Option 2: Use search query

Set `searchQuery` to your keyword and optionally `location` to filter by city/region.

## Input parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `searchUrls` | array | - | FirmenABC listing URLs to scrape |
| `searchQuery` | string | - | Search keyword (used if searchUrls is empty) |
| `location` | string | Wien | Location filter for search |
| `maxResults` | integer | 100 | Maximum companies to scrape |
| `includeDetails` | boolean | true | Fetch detail pages for full data |
| `proxyConfiguration` | object | Apify proxy | Proxy settings |

## Output example

```
{
  "id": "BBSNi",
  "name": "Famos Delikatessen",
  "description": null,
  "website": "https://www.famos-delikatessen.at",
  "phone": "+43 680 2119147",
  "fax": null,
  "email": "office@famos-delikatessen.at",
  "address": "Domgasse 10",
  "city": "St. Poelten",
  "postal_code": "3100",
  "country": "Austria",
  "country_code": "AT",
  "latitude": 48.2081,
  "longitude": 15.6267,
  "logo_url": "https://media.firmenabc.at/logos/abc123_L1.jpg",
  "categories": ["Delikatessengeschaeft / Feinkost in Sankt Poelten (Stadt)"],
  "opening_hours": "Monday 09:00-18:00; Tuesday 09:00-18:00",
  "rating": 5.0,
  "review_count": 1,
  "employee_count": null,
  "source_url": "https://www.firmenabc.at/famos-delikatessen_BBSNi",
  "source_platform": "firmenabc.at",
  "scraped_at": "2026-03-26T10:00:00Z"
}
```

## Austrian state codes

| Code | State |
| --- | --- |
| `bgld` | Burgenland |
| `ktn` | Kaernten (Carinthia) |
| `noe` | Niederoesterreich (Lower Austria) |
| `ooe` | Oberoesterreich (Upper Austria) |
| `sbg` | Salzburg |
| `stmk` | Steiermark (Styria) |
| `t` | Tirol (Tyrol) |
| `vbg` | Vorarlberg |
| `w` | Wien (Vienna) |

## Pricing

Pay-per-result pricing:

- **Start**: $0.005 per run
- **Listing result**: $0.002 per company (without detail page)
- **Detail result**: $0.005 per company (with detail page)

## Related Actors

**DACH Business Directories**

- [Herold.at Scraper](https://apify.com/santamaria-automations/herold-at-scraper) -- Austrian Yellow Pages
- [Gelbe Seiten Scraper](https://apify.com/santamaria-automations/gelbeseiten-de-scraper) -- German Yellow Pages
- [wlw.de Scraper](https://apify.com/santamaria-automations/wlw-de-scraper) -- German B2B supplier directory
- [Das Oertliche Scraper](https://apify.com/santamaria-automations/dasoertliche-de-scraper) -- German phone directory
- [search.ch Scraper](https://apify.com/santamaria-automations/search-ch-scraper) -- Swiss business directory
- [Europages Scraper](https://apify.com/santamaria-automations/europages-scraper) -- 30+ European countries

**Swiss Company Data**

- [Zefix.ch Scraper](https://apify.com/santamaria-automations/zefix-ch-scraper) -- Official Swiss commercial register
- [Moneyhouse.ch Scraper](https://apify.com/santamaria-automations/moneyhouse-ch-scraper) -- Swiss company registry

**Enrich your leads**

- [Website Email & Phone Scraper](https://apify.com/santamaria-automations/website-email-scraper) -- Extract emails and phones from company websites
- [Website Contact Extractor](https://apify.com/santamaria-automations/website-contact-extractor) -- Extract team members and decision-makers
- [Google Maps Scraper](https://apify.com/santamaria-automations/google-maps-scraper) -- Find businesses by location
- [Trustpilot Reviews Scraper](https://apify.com/santamaria-automations/trustpilot-scraper) -- Get company reviews and ratings