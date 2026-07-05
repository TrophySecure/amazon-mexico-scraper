[Amazon Mexico Scraper](https://apify.com/makework36/amazon-mexico-scraper?fpr=data)

# Amazon Mexico Scraper

Extract product data from **Amazon Mexico** (amazon.com.mx) by keyword search or direct ASIN. No API key, no account, no browser required.

## What data does it extract?

| Field | Description |
| --- | --- |
| `asin` | Amazon product ID |
| `title` | Full product title |
| `price` | Current price in MXN |
| `originalPrice` | Price before discount |
| `discount` | Discount percentage (e.g. `15%`) |
| `rating` | Average customer rating (0–5) |
| `reviewCount` | Number of customer reviews |
| `sellerName` | Name of the seller |
| `brand` | Product brand |
| `isPrime` | Amazon Prime eligible (`true`/`false`) |
| `availableQuantity` | Units in stock |
| `thumbnail` | Product image URL |
| `url` | Direct link to the product page |
| `scrapedAt` | ISO timestamp of extraction |

## Use cases

- **Price monitoring** — track competitor prices daily
- **Market research** — analyze product categories, ratings, and sellers
- **Inventory tracking** — monitor stock levels and availability
- **Lead generation** — find top-rated products and sellers in any niche
- **E-commerce intelligence** — compare prices across categories

## How to use

### Search by keyword

```
{
  "searchKeywords": ["iphone", "laptop gaming", "audífonos bluetooth"],
  "maxProducts": 100,
  "includeDetails": true
}
```

### Search by ASIN

```
{
  "asins": ["B0GQVJL6RT", "B0FQG2KYJF"],
  "includeDetails": true
}
```

### Fast mode (search page only, no product visit)

```
{
  "searchKeywords": ["zapatillas nike"],
  "maxProducts": 200,
  "includeDetails": false
}
```

## Input parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `searchKeywords` | array | — | Keywords to search (e.g. `"iphone"`) |
| `asins` | array | — | Product ASINs or full Amazon URLs |
| `maxProducts` | integer | `50` | Max products per keyword (`0` = unlimited) |
| `includeDetails` | boolean | `true` | Visit each product page for full data |

## Output example

```
{
  "asin": "B0CLN4B613",
  "title": "Apple iPhone 15 128GB Azul Desbloqueado (Reacondicionado) Esim",
  "price": 7999,
  "originalPrice": 8499,
  "discount": "6%",
  "rating": 4.0,
  "reviewCount": 797,
  "sellerName": "FontasticMX",
  "brand": "Amazon Renewed",
  "isPrime": true,
  "availableQuantity": 5,
  "thumbnail": "https://m.media-amazon.com/images/I/41aApj0ACOL._AC_UL320_.jpg",
  "url": "https://www.amazon.com.mx/dp/B0CLN4B613",
  "scrapedAt": "2026-03-27T22:57:40.000Z"
}
```

## Performance & cost

- **~10 seconds** for 10 products with full details
- **~160 products per search page** extracted
- Runs entirely on Apify infrastructure — no setup needed

## FAQ

**Does it require an Amazon account?**
No. It scrapes public product pages without any login.

**Does it work for all categories?**
Yes — electronics, clothing, home, sports, beauty, books, and more.

**How many products can I scrape?**
Amazon shows up to ~400 results per search query (20 pages). For unlimited volume, use multiple keywords.

**Is the data accurate?**
Prices and availability reflect real-time data at the moment of scraping.