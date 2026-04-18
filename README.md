# Forex Factory Calendar News Scraper

A Python-based web scraper that extracts forex economic calendar data from [Forex Factory](https://www.forexfactory.com/calendar) and exports it to CSV format. This tool helps traders and analysts collect historical and current forex news events with forecasts, actuals, and impact levels.

## Features

- **Automated Web Scraping**: Uses Selenium to dynamically scrape the Forex Factory calendar
- **Intelligent Filtering**: Filter by currency pairs (CAD, EUR, GBP, USD) and impact levels (red, orange, gray)
- **Timezone Support**: Convert timestamps to your preferred timezone (e.g., UTC, US/Eastern, Asia/Karachi)
- **CSV Export**: Save extracted data to CSV format for easy analysis
- **Configurable Parameters**: Easily customize scraping behavior through configuration file

## What Gets Scraped

The scraper extracts the following data for each economic event:

- **Date & Time**: Event date and time of release
- **Currency**: Affected currency pair
- **Impact Level**: Economic importance (Red=High, Orange=Medium, Gray=Low)
- **Event Name**: Description of the economic event
- **Forecast**: Expected value
- **Previous**: Previously reported value
- **Actual**: Actual reported value (when available)

## Requirements

- Python 3.7+
- Google Chrome browser (for Selenium WebDriver)
- Libraries: `selenium`, `pandas`, `pytz`, `webdriver-manager`

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/forex_factory_calendar_news_scraper.git
cd forex_factory_calendar_news_scraper
```

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

Or install manually:
```bash
pip install selenium pandas pytz webdriver-manager
```

## Configuration

Edit `config.py` to customize the scraper behavior:

```python
# Filter by currency codes
ALLOWED_CURRENCY_CODES = ['CAD', 'EUR', 'GBP', 'USD']

# Filter by impact levels
ALLOWED_IMPACT_COLORS = ['red', 'orange', 'gray']

# Set your preferred timezone
TARGET_TIMEZONE = "Asia/Karachi"  # or "UTC", "US/Eastern", "Europe/London", etc.
```

### Supported Timezones

- `UTC` - Coordinated Universal Time
- `US/Eastern` - Eastern Time
- `US/Central` - Central Time
- `US/Pacific` - Pacific Time
- `Europe/London` - UK Time
- `Europe/Paris` - Central European Time
- `Asia/Karachi` - Pakistan Standard Time
- `Asia/Kolkata` - India Standard Time
- And all other standard IANA timezone identifiers

## Usage

### Full Scraper (Recommended)

For comprehensive data collection with all filtering and processing:

```bash
python scraper.py --month this --headless
```

**Arguments:**
- `--month`: Target month (`this`, `next`, or month number)
- `--headless`: Run browser in headless mode (no UI window)

### Simple Scraper

For quick testing or basic data collection:

```bash
python simple_scrape.py
```

## Output

The scraper generates a CSV file in the `news/` folder with the following structure:

| Date | Time | Currency | Impact | Event | Forecast | Actual | Previous |
|------|------|----------|--------|-------|----------|--------|----------|
| 01/09/2025 | 08:30 | USD | Red | Non-Farm Payroll | 100K | 101K | 99K |
| 01/09/2025 | 10:00 | EUR | Orange | Industrial Production | 0.5% | 0.6% | 0.4% |

## File Structure

```
forex_factory_calendar_news_scraper/
├── config.py              # Configuration settings
├── scraper.py             # Main scraper implementation
├── simple_scrape.py       # Simplified scraper variant
├── utils.py               # Utility functions
├── requirements.txt       # Python dependencies
├── README.md              # This file
└── news/                  # Output directory for CSV files
    └── [Month]_[Year]_news.csv
```

## How It Works

1. **Initialize WebDriver**: Launches a Chrome browser (headless or visible)
2. **Navigate to Calendar**: Visits the Forex Factory calendar website
3. **Scroll & Load Data**: Scrolls to load all available events
4. **Parse Elements**: Extracts data from HTML elements using CSS class names
5. **Filter Data**: Applies currency and impact level filters
6. **Process Timestamps**: Converts times to your preferred timezone
7. **Export to CSV**: Saves cleaned data to a timestamped CSV file

## Troubleshooting

### Chrome WebDriver Issues
The scraper uses `webdriver-manager` to automatically handle Chrome driver installation. If issues persist:

```bash
pip install --upgrade webdriver-manager
```

### Empty Results
- Verify your internet connection
- Check if Forex Factory has changed their website structure (CSS class names)
- Increase scroll wait time in `scroll_to_end()` function

### Timezone Errors
Ensure you're using a valid IANA timezone identifier. Check [this list](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) for valid options.

## Performance Tips

- Use `--headless` mode for faster performance
- Adjust scroll wait times in `scraper.py` based on your internet speed
- Run scraper during off-peak hours for faster execution
- Consider scheduling with cron (Linux/Mac) or Task Scheduler (Windows)

## Limitations

- Depends on Forex Factory's website structure (changes may break scraper)
- Requires active internet connection
- Some historical data may not be available on Forex Factory
- Rate limiting: Avoid excessive requests to respect server resources


---

**Last Updated**: April 2025  
**Python Version**: 3.7+  
**Status**: Active Development
