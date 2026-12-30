<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=kinguin-scraper"><img src="images/banner.png" alt="Kinguin Scraper API by Piloterr – scrape Kinguin data as JSON" width="100%"></a>
</p>

# Kinguin Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=kinguin-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Kinguin Scraper API** lets you extract public data from Kinguin as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Kinguin Product API** — Read one Kinguin product page by its URL and get the name, lowest offer price, stock, platform, region, genres and languages.
- **Kinguin Search API** — Search Kinguin, a digital game key marketplace, by keyword or listing URL and get names, prices and links.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Kinguin Product API](#kinguin-product-api) | `/v2/kinguin/product` | 200 | Read one Kinguin product page by its URL and get the name, lowest offer price, stock, platform, region, genres and languages. |
| [Kinguin Search API](#kinguin-search-api) | `/v2/kinguin/search` | 200 | Search Kinguin, a digital game key marketplace, by keyword or listing URL and get names, prices and links. |

## Table of contents

- [How it works](#how-it-works)
- [Kinguin Product API](#kinguin-product-api)
- [Kinguin Search API](#kinguin-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=kinguin-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Kinguin Product API

Read one Kinguin product page by its URL and get the name, lowest offer price, stock, platform, region, genres and languages.

`GET | POST https://api.piloterr.com/v2/kinguin/product` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full URL of a kinguin.net product page. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/kinguin/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.kinguin.net/category/80483/celeste-pc-steam-cd-key",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type KinguinProduct = {
  id?: string;
  url?: string;
  name?: string;
  image?: string;
  price?: number;
  genres?: string[];
  region?: string;
  currency?: string;
  in_stock?: boolean;
  platform?: string;
  languages?: string[];
  age_rating?: string;
  metacritic?: number;
  offer_count?: number;
  steam_price?: number;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.kinguin.net/category/80483/celeste-pc-steam-cd-key",
});

const response = await fetch(`https://api.piloterr.com/v2/kinguin/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as KinguinProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/kinguin/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.kinguin.net/category/80483/celeste-pc-steam-cd-key"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "80483",
  "url": "https://www.kinguin.net/category/80483/celeste-pc-steam-cd-key",
  "name": "Celeste PC Steam CD Key",
  "image": "https://static.kinguin.net/media/catalog/category/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/mmmm_44_5.jpg",
  "price": 2.36,
  "genres": [
    "Action",
    "Adventure"
  ],
  "region": "REGION FREE",
  "currency": "EUR",
  "in_stock": true,
  "platform": "Steam",
  "languages": [
    "German",
    "English"
  ],
  "age_rating": "PEGI 7",
  "metacritic": 88,
  "offer_count": 21,
  "steam_price": 19.99,
  "price_display": "€2.36"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Kinguin product number. |
| `url` | string | Canonical URL of the product page. |
| `name` | string | Product name. |
| `image` | string | Main product image. |
| `price` | number | Price of the cheapest offer. |
| `genres` | string[] | Game genres. |
| `region` | string | Activation region. |
| `currency` | string | Currency code of the price. |
| `in_stock` | boolean | False when the page reports the product out of stock. |
| `platform` | string | Platform the key is for. |
| `languages` | string[] | Supported languages. |
| `age_rating` | string | PEGI age rating. |
| `metacritic` | integer | Metacritic score shown on the page. |
| `offer_count` | integer | Number of offers for the product. |
| `steam_price` | number | Steam store price reported by the page. |
| `price_display` | string | Price with its currency symbol. |

## Kinguin Search API

Search Kinguin, a digital game key marketplace, by keyword or listing URL and get names, prices and links.

`GET | POST https://api.piloterr.com/v2/kinguin/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword, or a kinguin.net listing URL that carries a phrase or q value. |
| `page` | number | — | Result page, a positive whole number. A value other than 1 replaces the page written in a listing URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/kinguin/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "celeste",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type KinguinSearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    image?: string;
    price?: number;
    currency?: string;
    product_type?: string;
    release_date?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "celeste",
});

const response = await fetch(`https://api.piloterr.com/v2/kinguin/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as KinguinSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/kinguin/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "celeste"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "209917",
      "url": "https://www.kinguin.net/category/209917/celeste-fr-steam-cd-key",
      "name": "Celeste FR Steam CD Key",
      "image": "https://static.kinguin.net/media/catalog/category/cache/1/hi_image/9df78eab33525d08d6e5fb8d27136e95/888_167_5.png",
      "price": 2.62,
      "currency": "EUR",
      "product_type": "GAME",
      "release_date": "2018-01-25",
      "price_display": "€2.62"
    },
    {
      "id": "91214",
      "url": "https://www.kinguin.net/category/91214/dawn-of-the-celestialpod-pc-steam-cd-key",
      "name": "Dawn of the Celestialpod PC Steam CD Key",
      "image": "https://static.kinguin.net/media/images/products/_DOCPHi.jpg",
      "price": 211.99,
      "currency": "EUR",
      "product_type": "GAME",
      "release_date": "2018-06-12",
      "price_display": "€211.99"
    }
  ],
  "pagination": {
    "next": "https://www.kinguin.net/listing?phrase=celeste&page=2&size=25",
    "page": 1,
    "per_page": 25,
    "total_pages": 3,
    "total_results": 56
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Listings of the page: id, name, url, price, price_display, currency, image, release_date, product_type. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].image` | string |  |
| `results[].price` | number |  |
| `results[].currency` | string |  |
| `results[].product_type` | string |  |
| `results[].release_date` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages and next, the listing URL of the following page or null. |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Kinguin plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=kinguin-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Kinguin?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/kinguin/product` **200**, `/v2/kinguin/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=kinguin-scraper) for plans.

### What data does the Kinguin API return?

Each endpoint returns structured JSON: **Kinguin Product** — `id`, `url`, `name`, `image`, `price`, `genres`; **Kinguin Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].image`, `results[].price`.

### How do I paginate Kinguin results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=kinguin-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=kinguin-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=kinguin-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=kinguin-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Kinguin is a trademark of its respective owner. This repository is not affiliated with or endorsed by Kinguin. Examples are released under the MIT license.</sub>
