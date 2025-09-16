# web_scrapping_plotting
# Stock Price and Revenue Dashboard with Python
This project utilizes Python to scrape and visualize financial data for Tesla (TSLA) and GameStop (GME). It retrieves historical stock prices and revenue data, then presents this information in interactive dashboards to show the relationship between stock price and revenue over time.

# Features
Stock Data Retrieval: Fetches historical stock prices for TSLA and GME using the yfinance library.

Revenue Data Scraping: Scrapes revenue data from Stock Analysis using requests and BeautifulSoup.

Data Processing: Cleans and processes the scraped data using pandas.

Interactive Visualizations: Creates interactive dashboards using plotly to display stock prices and revenue on a single chart.

# Technologies Used
Python

yfinance: For fetching stock data.

requests: For making web requests.

BeautifulSoup: For parsing HTML content.

pandas: For data manipulation.

plotly: For creating interactive visualizations.

# How to Run the Project
Clone the repository:

(((git clone https://github.com/Susruth-23BCE5060/web_scrapping_plotting.git

cd web_scrapping_plotting)))

Install the dependencies:

(((pip install yfinance requests bs4 pandas plotly)))

Run the Jupyter Notebook:

Open the webscrapping_proj.ipynb file in a Jupyter environment and run all the cells.

# Results

The notebook generates two interactive charts:

Tesla (TSLA) Dashboard: Compares Tesla's stock price to its revenue.

GameStop (GME) Dashboard: Compares GameStop's stock price to its revenue.

# Future Improvements

Add more companies to the analysis.

Incorporate other financial metrics.

Develop a web application for the dashboards.

Automate the data fetching process.
