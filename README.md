# London Stock Analysis Dashboard (Power BI)

An interactive Power BI dashboard analyzing the historical stock performance of five major UK retail companies listed on the London Stock Exchange (LSE) from **2021 to 2026**.

<img width="1140" height="641" alt="Screenshot 2026-12-18 at 5 07 06 PM" src="https://github.com/user-attachments/assets/005d4cd9-c036-45f2-8a4b-d01ef9152ba2" />


## Project Overview

This project tracks, compares, and visualizes daily stock market data (in GBP / GBX) for leading UK supermarkets and retail giants. Historical data is extracted programmatically using the **Yahoo Finance API (`yfinance`)**, processed and transformed using **PySpark**, exported to CSV, and visualized in **Microsoft Power BI**.

### Companies Analyzed

| Company | Ticker Symbol (LSE) | 
| ----- | ----- | 
| **B&M European Value Retail** | `BME.L` | 
| **Marks & Spencer Group** | `MKS.L` | 
| **Ocado Group** | `OCDO.L` | 
| **J Sainsbury plc** | `SBRY.L` | 
| **Tesco plc** | `TSCO.L` | 

## Data Extraction & ETL Pipeline (Python / PySpark)

Stock data is pulled for each retailer over a 5-year period using a Python script combining **`yfinance`**, **Pandas**, and **PySpark**.

### How the Script Works
1. **API Data Fetch (`yfinance`):** Connects to Yahoo Finance using the LSE ticker (e.g., `TSCO.L`) and retrieves 5 years of daily historical data (`period="5Y"`).
2. **Date Formatting (Pandas):** Resets the DataFrame index and standardizes the `Date` column to `YYYY-MM-DD` string format.
3. **Spark DataFrame Conversion & Cleaning:** Loads the data into a PySpark DataFrame, rounds price columns (`open`, `high`, `low`, `close`) to 2 decimal places, casts `volume` to an integer, and explicitly maps the `Symbol` column.
4. **Schema Enforcement & Export:** Reorders the columns (`Symbol`, `date`, `open`, `high`, `low`, `close`, `volume`), merges the output into a single partition with `coalesce(1)`, and writes the cleaned dataset to a CSV file with headers for Power BI ingestion.

### Script (`TSCO.L`)
```python
# Tesco Stock Code: TSCO.L
ticker = yf.Ticker("TSCO.L")
hist = ticker.history(period="5Y")
pde = hist.reset_index()
pde["Date"] = pde["Date"].dt.strftime("%Y-%m-%d")
sdf = spark.createDataFrame(pde)

symbol = sdf.select("Symbol").first()[0] if "Symbol" in sdf.columns else "TSCO.L"

rows = [
    {
        "Symbol": symbol,
        "date": row["Date"],
        "open": round(float(row["Open"]), 2),
        "high": round(float(row["High"]), 2),
        "low": round(float(row["Low"]), 2),
        "close": round(float(row["Close"]), 2),
        "volume": int(row["Volume"])
    }
    for row in sdf.collect()
]

flat_df = spark.createDataFrame(rows)
flat_df = flat_df.select(
    col("Symbol"),
    col("date"),
    col("open"),
    col("high"),
    col("low"),
    col("close"),
    col("volume")
)

flat_df.show()
flat_df.coalesce(1).write.csv(
    '/Users/kirpidatala/Downloads/DA Project/UK Stock API Data Project/tSCO_stock_history.csv',
    header=True,
    mode='overwrite'
)
```
*(Note: The same script pattern is applied for `BME.L`, `MKS.L`, `OCDO.L`, and `SBRY.L` to generate their respective CSV files before combining them in Power BI.)*

## Dashboard Features

* **Interactive Slicers:**
  * **Symbol Dropdown:** Filter the entire report by a specific stock ticker or view all five companies simultaneously.
  * **Date Hierarchy Slicer:** Filter data across individual years (`2021` – `2026`) or drill down into specific periods.
* **Stocks Trend Line Chart (London GBP):**
  * Tracks daily stock price movements from 2022 through 2026 with color-coded series for easy comparison across retailers.
* **Top Performing Stocks Bar Chart:**
  * Ranks the five companies based on performance metrics (e.g., relative/normalized share comparison).
* **Detailed Stock Data Table:**
  * Displays granular historical trading records including `Symbol`, `Date`, `Open`, `Close`, `Low`, `High`, and `Volume`.

## Data Model Structure

The Power BI semantic model consists of a consolidated table alongside individual stock tables:

* **`All Stocks`**: Combined dataset containing:
  * `Symbol`
  * `date`
  * `open`
  * `high`
  * `low`
  * `close`
  * `volume`
* **Individual Stock Tables**: `B&M Stocks`, `M&S Stocks`, `Ocado Stocks`, `Sainsburys Stocks`, and `Tesco Stocks`.

## Key Visual Insights

* **Ocado (`OCDO.L`)** experienced the highest peak and sharpest volatility, starting above 1,500 in early 2022 before trending down and stabilizing closer to the other retailers by 2025–2026.
* **Tesco (`TSCO.L`)**, **Marks & Spencer (`MKS.L`)**, and **Sainsbury's (`SBRY.L`)** demonstrated comparatively steadier trajectories, showing gradual upward momentum into 2026.
* **B&M (`BME.L`)** maintained strong mid-range performance early on before converging near the other UK retail stocks toward 2025–2026.

## How to Use

1. **Clone the repository:**
   ```bash
   git clone 'https://github.com/ShreyaTangirala67/UK-Stocks-Data-Project.git'
   ```
2. **Run the Data Extraction Script (Optional):**
   * Ensure you have `yfinance`, `pandas`, and `pyspark` installed (`pip install yfinance pandas pyspark`).
   * Update the output file path in the script to your local directory and run it for each ticker (`BME.L`, `MKS.L`, `OCDO.L`, `SBRY.L`, `TSCO.L`).
3. **Open in Power BI Desktop:**
   * Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) if you haven't already.
   * Open the `.pbix` file included in this repository.
4. **Explore the Report:**
   * Use the **Symbol** and **Date** slicers on the left panel to slice the trend chart, ranking chart, and raw data table.

## Tools & Technologies

* **Python** (`yfinance`, `pandas`)
* **Apache Spark / PySpark** (Data Transformation & CSV Export)
* **Microsoft Power BI Desktop** (Data Modeling, DAX, Interactive Visualizations)
* **Yahoo Finance API / London Stock Exchange (LSE) Data** (2021–2026)

## Future Improvements

* Parameterize the Python script to loop through all five tickers and export a single combined CSV automatically.
* Add Moving Average (50-day / 200-day) trendlines using DAX.
* Include Year-over-Year (YoY) % return KPI cards at the top of the report.
* Add automated data refresh via a Python/Power Query web connector.



