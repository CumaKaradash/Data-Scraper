# Data Scraper Lite

A lightweight scraping tool that automatically extracts product information (name, price, image, link) from e-commerce sites (Amazon, Trendyol, etc.) and downloads it as an Excel-compatible CSV file.

<img src="docs/screenshot.png" alt="Product Scraper popup" width="360">

## Features

- **Multi-Platform Support:**
  - Amazon
  - Trendyol
  - Other sites (via generic fallback selectors)
- **Smart Detection:** Automatically picks the right CSS selectors based on the page structure.
- **Data Cleaning:** Removes extra whitespace and commas that would break the CSV format from price and title fields.
- **Excel-Compatible Output:** Creates the CSV with **BOM (Byte Order Mark)** support so non-ASCII characters display correctly.
- **Visual Notifications:** Informs the user via the popup when products are found or an error occurs.

## Output Format (CSV)

| Product Name | Price | Image Link | Product Link |
|--------------|-------|------------|--------------|
| Sample Product | 100 TL | http://img... | http://site... |

## Usage

1. Open a page on an e-commerce site (e.g. Amazon search results).
2. Click the extension icon.
3. Press the **"Scrape"** button.
4. Once the data is collected, a `products_[timestamp].csv` file downloads automatically.

## License

[MIT](LICENSE)
