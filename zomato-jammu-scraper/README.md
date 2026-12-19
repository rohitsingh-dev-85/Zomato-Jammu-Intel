# Zomato Market Intelligence Pipeline

Python data extraction and cleaning pipeline for collecting regional restaurant listings, ratings, and pricing data into a structured SQLite database for analysis.

## Tech Stack

- Python
- BeautifulSoup4, Selenium
- Pandas, SQLite

## Structure

- `zomato-jammu-scraper/scraper/` — Page extraction and parsing scripts
- `zomato-jammu-scraper/database/` — SQLite schema and persistence helpers
- `zomato-jammu-scraper/config.py` — Target URLs and runtime settings
- `zomato-jammu-scraper/main.py` — Pipeline runner

## Running Locally

```bash
git clone https://github.com/rohitsingh-dev-85/Zomato-Jammu-Intel.git
cd Zomato-Jammu-Intel/zomato-jammu-scraper
pip install -r requirements.txt
python main.py
```
