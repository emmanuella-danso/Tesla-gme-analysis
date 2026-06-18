# 📈 Stock Data Extraction and Visualization (Tesla & GameStop)

## 📌 Project Overview

This project demonstrates how to extract, clean, and visualize financial stock data using Python. It combines API-based data collection and web scraping techniques to analyze historical stock prices and revenue trends for **Tesla (TSLA)** and **GameStop (GME)**.

The goal is to build a simple dashboard-style visualization that compares stock price movements with company revenue over time.

---

## 🎯 Objectives

- Extract historical stock price data using the `yfinance` API
- Scrape financial revenue data using `BeautifulSoup`
- Clean and transform real-world financial datasets
- Merge stock price and revenue insights
- Visualize trends using `matplotlib`
- Build a reusable financial plotting function

---

## 🧰 Tools & Technologies

- Python 🐍
- pandas
- yfinance (Yahoo Finance API)
- requests
- BeautifulSoup (bs4)
- matplotlib

---

## 📊 Datasets Used

- Tesla (TSLA) stock data from Yahoo Finance via `yfinance`
- GameStop (GME) stock data from Yahoo Finance via `yfinance`
- Revenue data scraped from IBM Skills Network course datasets

---

## ⚙️ Project Workflow

### 1. Stock Data Extraction
- Used `yfinance.Ticker()` to access stock data
- Retrieved full historical dataset using `history(period="max")`
- Reset index for proper time-series structure

### 2. Web Scraping Revenue Data
- Used `requests` to fetch HTML pages
- Parsed tables using `BeautifulSoup`
- Extracted revenue data into structured pandas DataFrames

### 3. Data Cleaning
- Removed `$` symbols and commas from revenue values
- Converted string values to numeric format
- Handled missing and null values

### 4. Data Visualization
- Created a reusable function `make_graph()`
- Plotted:
  - Stock closing price over time
  - Revenue over time
- Compared financial performance visually

---

## 📉 Key Visualizations

This project generates side-by-side financial charts for:

- 📊 Tesla: Stock Price vs Revenue  
- 📊 GameStop: Stock Price vs Revenue  

These visualizations help identify relationships between market behavior and company financial performance.

---

## 🧠 Key Learnings

- Working with financial APIs (`yfinance`)
- Web scraping structured HTML tables
- Cleaning real-world financial datasets
- Time-series data handling in pandas
- Building reusable visualization functions
- Combining multiple data sources for analysis

---

## 🚀 How to Run This Project

Install dependencies:

```bash
pip install yfinance pandas requests beautifulsoup4 matplotlib

Run in Jupyter Notebook:
jupyter notebook

##📁 Project Structure
stock-data-analysis/
│
├── stock_analysis.ipynb
├── README.md




##📌 Author

This project was completed as part of the IBM Data Science Professional Certificate (Coursera).

##⚠️ Disclaimer

This project is for educational purposes only and does not constitute financial advice.
