# SEO Scraper

A Python-based tool designed to scrape Google search results for specific keywords and save the data (Ranking, Company Name, and Website URL) into a CSV file.

## Features
* **Automated Browsing:** Uses `undetected-chromedriver` and Selenium to mimic human browsing behavior.
* **Data Extraction:** Parses search result pages using BeautifulSoup to extract company names and URLs.
* **Duplicate Handling:** Automatically filters out duplicate entries during the scraping process.
* **CSV Export:** Saves the scraped rankings and details to a structured CSV file named `seo_f.csv`.

## Prerequisites

* Python 3.x
* Google Chrome browser installed.

## Installation

1.  **Clone the repository** (or download the source files).
2.  **Install Dependencies**
    Install the required Python packages listed in `requirement.txt`:

    ```bash
    pip install -r requirement.txt
    ```

    Key dependencies include `selenium`, `beautifulsoup4`, `pandas`, and `undetected-chromedriver`.

## Usage

1.  **Configure the Search Query**
    By default, the script searches for **"web development companies"**. You can change this by modifying the `query` variable in `main.py`:

    ```python
    query = "web development companies"
    ```
   

2.  **Run the Script**
    Execute the main script from your terminal:

    ```bash
    python main.py
    ```
   

3.  **Process**
    * The script will launch a Chrome browser instance.
    * It will navigate to Google and perform the search.
    * The browser will close automatically after scraping is complete.

## Output

The script generates a file named **`seo_f.csv`** in the same directory. The CSV contains the following columns:

* **Ranking:** The position of the result on the search page.
* **Name:** The title/name of the website or company.
* **Site:** The direct URL to the website.

**Example Output:**
```csv
Ranking,Name,Site
1,GoodFirms,[https://www.goodfirms.co/companies/web-development-agency](https://www.goodfirms.co/companies/web-development-agency)
2,DesignRush,[https://www.designrush.com/agency/web-development-companies](https://www.designrush.com/agency/web-development-companies)
3,DevsClub,[https://www.devsclub.gr/the-20-richest-programmers-in-the-world/](https://www.devsclub.gr/the-20-richest-programmers-in-the-world/)
