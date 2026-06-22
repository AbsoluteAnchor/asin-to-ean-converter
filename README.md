[Asin To Ean Converter](https://apify.com/easyparser/asin-to-ean-converter?fpr=data)

# Free EAN/UPC to ASIN Converter

Convert Amazon ASINs to EAN/UPC barcodes, or look up barcodes (UPC, EAN, GTIN, ISBN, JAN, MINSAN) to find their matching Amazon ASINs. Powered by [Easyparser's](https://easyparser.com) real-time bidirectional Amazon Product Lookup API.

> **No API key required to get started.** This actor includes a shared demo key so you can try it immediately. For higher limits and bulk processing, [sign up free at Easyparser](https://app.easyparser.com/signup).

---

## What This Actor Returns

This actor supports **two-way identifier conversion** between Amazon ASINs and global barcodes:

- **ASIN to EAN/UPC**: Provide an Amazon ASIN and receive its associated UPC, EAN, and other barcode identifiers
- **EAN/UPC to ASIN**: Provide a barcode (UPC, EAN, GTIN, ISBN, JAN, MINSAN) and receive the matching Amazon ASIN and full product details

Each result includes:

- ASIN
- Product title, brand, and manufacturer
- All matched identifiers (UPC, EAN, GTIN, etc.)
- Amazon product page link
- Main image and thumbnail image URLs
- Country code and total product count

### Output Fields

| Field | Type | Description |
| --- | --- | --- |
| `asin` | string | Amazon Standard Identification Number |
| `title` | string | Official product title |
| `brand` | string | Product brand |
| `manufacturer` | string | Manufacturer name |
| `identifiers` | array | All matched product codes (UPC, EAN, GTIN, etc.) |
| `link` | string | Amazon product page URL |
| `image_url` | string | Main product image URL |
| `main_image` | object | Main image with ID and full URL |
| `thumb_image` | object | Thumbnail image with ID and URL |
| `thumb_string_url` | string | Thumbnail image URL (string) |
| `country_code` | string | Amazon marketplace country code |
| `total_product_count` | number | Total number of matching products |

---

## How to Use

### Option A - Try It Now (No Sign-Up)

Just fill in the `identifier` and run. A shared Easyparser key is built in for demo use.

### Option B - Use Your Own API Key (Recommended for Scale)

1. Sign up for free at [app.easyparser.com/signup](https://app.easyparser.com/signup) - **100 free credits/month**, no credit card required
2. Copy your API key from the [Plan Page](https://app.easyparser.com/account/plan)
3. Paste it into the `api_key` field for higher limits and dedicated usage

---

## Input Fields

| Field | Required | Default | Description |
| --- | --- | --- | --- |
| `identifier` | Yes |  | The ASIN or barcode value (e.g., `B00FEUHH5M` or `0012000809941`) |
| `identifier_type` | Yes |  | Type: `ASIN`, `UPC`, `EAN`, `GTIN`, `ISBN`, `JAN`, `MINSAN` |
| `domain` | Yes |  | Amazon marketplace (e.g., `.com`, `.co.uk`, `.de`) |
| `api_key` | No | shared demo key | Your personal Easyparser API key for higher limits |

### Supported Identifier Types

| Type | Description | Example |
| --- | --- | --- |
| `ASIN` | Amazon Standard Identification Number | `B00FEUHH5M` |
| `UPC` | Universal Product Code | `012000809941` |
| `EAN` | European Article Number | `0012000809941` |
| `GTIN` | Global Trade Item Number | `00012000809941` |
| `ISBN` | International Standard Book Number | `9780140449136` |
| `JAN` | Japanese Article Number | `4901777200852` |
| `MINSAN` | Italian Ministry of Health Code | `023701` |

---

## Example

### Convert ASIN to EAN

**Input:**

```
{
  "identifier": "B00FEUHH5M",
  "identifier_type": "ASIN",
  "domain": ".com"
}
```

**Output:**

```
{
  "asin": "B00FEUHH5M",
  "title": "Pepsi, 12 Oz Per Can, Case Of 24 Cans",
  "brand": "Pepsi",
  "manufacturer": "PEPSI-COLA NORTH AMERICA INC.",
  "identifiers": [
    { "type": "upc", "value": "012000809941" },
    { "type": "ean", "value": "0012000809941" }
  ],
  "link": "https://www.amazon.com/dp/B00FEUHH5M",
  "image_url": "https://m.media-amazon.com/images/I/71ZpmV7EpkL.jpg",
  "country_code": "US",
  "total_product_count": 1
}
```

### Convert EAN to ASIN

**Input:**

```
{
  "identifier": "0012000809941",
  "identifier_type": "EAN",
  "domain": ".com"
}
```

**Output:** Same structure - ASIN and full product details resolved from the EAN barcode.

---

## Use Cases

- **Barcode to ASIN**: Transform UPC, EAN, or GTIN barcodes into Amazon ASINs and full product data in real time
- **ASIN to Barcode**: Retrieve UPC, EAN from any ASIN for cross-marketplace listing
- **Catalog Data Enrichment**: Connect ASINs with UPC/EAN values, add titles, brand, and manufacturer data
- **Automated Catalog Matching**: Match supplier barcodes to Amazon ASINs at scale
- **Inventory Management & ERP Integration**: Bridge your ERP/WMS with live Amazon data
- **Global Arbitrage & Cross-Border Sales**: Convert ASINs to UPC/EAN for cross-marketplace matching
- **Retail Arbitrage**: Find Amazon listings from physical store barcodes instantly
- **Multi-Channel E-Commerce Sync**: Keep eBay, Walmart, Shopify, and Amazon catalogs in sync
- **Catalog Cleanup & Standardization**: Normalize product records across identifier formats

---

## Need More?

For **better pricing**, **higher limits**, and **dedicated throughput**:

- 🚀 [Sign Up Free](https://app.easyparser.com/signup) - 100 credits/month, no credit card
- 💰 [View Pricing Plans](https://easyparser.com/pricing)
- 🎮 [Try the API Playground](https://app.easyparser.com/playground)
- 📄 [Full Documentation](https://easyparser.gitbook.io/easyparser-documentation/real-time-integration/product-lookup)

---

## Related Actors

- [Free Amazon Product Detail Scraper](https://apify.com/easyparser/amazon-product-detail): Full product data including title, price, ratings, images, specifications, and variants
- [Free Amazon Product Offers Scraper](https://apify.com/easyparser/amazon-product-offers): All seller offers with pricing, Buy Box winner, and fulfillment details
- [Free Amazon Package Dimensions and Shipping Weight](https://apify.com/easyparser/amazon-package-dimensions): Package dimensions, shipping weight, FBA fee category
- [Free Amazon Sales History & Analytics](https://apify.com/easyparser/amazon-sales-history): Weekly BSR, price, and traffic history up to 12 months

---

## About Easyparser

[Easyparser](https://easyparser.com) is a real-time Amazon scraping API built for developers and data teams. No IP blocks, no CAPTCHAs, fast response times.