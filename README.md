# Web Scraping – Books, IMDb Top 250 and World Weather

Python scrapers that extract structured data from three websites, clean it into **pandas** DataFrames and export each dataset to **CSV**. The notebook covers pagination, browser-like request headers and HTML table parsing.

**Author:** Vaibhav Sharma (B.E. ECE, CS Minor, Thapar Institute of Engineering & Technology)

---

## Scrapers

| # | Source | Fields extracted | Output |
|---|--------|------------------|--------|
| 1 | [Books to Scrape](https://books.toscrape.com/) | Title, price, availability, star rating | `books.csv` |
| 2 | [IMDb Top 250](https://www.imdb.com/chart/top/) | Rank, title, year of release, IMDb rating | `imdb_top250.csv` |
| 3 | [timeanddate.com – World Weather](https://www.timeanddate.com/weather/) | City, temperature, weather condition | `weather.csv` |

### How each scraper works

1. **Books:** starts at page 1, parses every `product_pod` card with BeautifulSoup, then follows the **Next** link until the last page, so books from all pages are collected.
2. **IMDb:** sends a request with browser-like `User-Agent` and `Accept-Language` headers (to avoid 403 errors), parses the chart list, and separates rank, title, year and rating with string parsing and regular expressions.
3. **Weather:** finds the city weather table, reads each row's cells, and takes the condition from the weather icon's `alt` text when available.

---

## Tech Stack

Python · Requests · BeautifulSoup (bs4) · pandas · regular expressions · Selenium and webdriver-manager (installed for browser-based scraping)

---

## Repository Structure

| File | Purpose |
|------|---------|
| `WEBSCRAPING.ipynb` | All three scrapers with their outputs |
| `requirements.txt` | Python dependencies |

---

## Getting Started

```bash
git clone https://github.com/VENOMDANGER2004/WEB-SCRAPPING.git
cd WEB-SCRAPPING
pip install -r requirements.txt
jupyter notebook WEBSCRAPING.ipynb
```

Run the cells in order. Each scraper writes its CSV file to the working folder. The notebook also runs in Google Colab.

---

## Notes

- **IMDb:** the chart page returns only the first 25 movies to a plain HTTP request; the rest load through JavaScript. Collecting all 250 needs a browser-driven scraper (Selenium or Playwright).
- **Weather:** the site's table layout can change. Check the column order if the temperature column shows a different value.
- Scrape responsibly: follow each site's terms of use and `robots.txt`, and avoid sending many requests in a short time.

---

## License

Boost Software License 1.0. See [`LICENSE`](LICENSE).
