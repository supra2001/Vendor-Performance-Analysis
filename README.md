# Vendor Performance Analysis

This project analyzes vendor performance by integrating multiple datasets to provide actionable insights for procurement, inventory management, and supplier evaluation. The workflow combines data from purchases, sales, purchase prices, and vendor invoices to create a comprehensive vendor summary.

## Project Objective

The main objectives of this project are to:

- Assess vendor performance across key financial and operational metrics.
- Identify top-performing and underperforming vendors.
- Provide insights to optimize procurement strategy and inventory management.
- Enable interactive visualization of vendor metrics for better decision-making.

## Key Features

- **Data Integration**: Merges multiple data sources into a single vendor summary table.
- **Metric Calculations**: Computes key performance indicators including:
  - Gross Profit
  - Profit Margin
  - Stock Turnover
  - Sales-to-Purchase Ratio
- **Data Cleaning & Transformation**: Handles missing values, performs calculations, and prepares data for analysis.
- **Visualization**: Interactive Power BI dashboard to explore vendor performance trends.

## Project Structure

- `data/` : Folder containing raw CSV files.
- `inventory.db` : SQLite database storing ingested data.
- `scripts/` : Python scripts
  - `ingestion_db.py` : Ingest CSV files into the SQLite database with logging.
  - `get_vendor_summary.py` : Merge tables, clean data, and calculate performance metrics.
- `notebooks/` : Jupyter Notebooks
  - `Exploratory_Data_Analysis.ipynb` : Data exploration and visualization.
  - `Vendor-Performance_Analysis.ipynb` : Complete workflow and insights.
  - `notebooks\data_ingestion.ipynb` : Notebook to load raw CSV files into the SQLite database and verify successful ingestion.
- `dashboards/` : Power BI files
  - `Vendor_Performance_Dashboard.pbix` : Interactive dashboard.
  - `Vendor_Performance_Dashboard.pdf` : Exported dashboard report.
- `logs/` : Log files for data ingestion and vendor summary creation.
- `Vendor_Performance_Analysis_Report.pdf` : PDF report of the Power BI dashboard summarizing vendor performance insights.

 > **Note:** Some files are excluded from the GitHub repository due to their large size:  
> - `inventory.db` (~2.5 GB) – SQLite database storing all ingested data.  
> - `data/sales.csv` (~2 GB) – Raw sales data.  
> - `data/purchases.csv` (~1 GB) – Raw purchase data.  
>
> These files are not included to keep the repository lightweight. 
> To run this project, you can use smaller sample CSVs provided (if any) or obtain the full dataset externally. 
> Run `scripts/ingestion_db.py` or `notebooks/data_ingestion.ipynb` to generate the database from the CSV files.


## Workflow

1. **Data Ingestion**
   - Load multiple CSV files into the SQLite database using `scripts/ingestion_db.py`.
   - Logs record the ingestion process for traceability.

2. **Data Cleaning & Preparation**
   - Merge relevant tables: purchases, sales, purchase prices, and vendor invoices.
   - Handle missing or inconsistent data.
   - Compute additional metrics such as Gross Profit, Profit Margin, Stock Turnover, and Sales-to-Purchase Ratio using `scripts/get_vendor_summary.py`.

3. **Exploratory Data Analysis**
   - Visualize vendor metrics to identify patterns, outliers, and trends.
   - Insights help understand vendor efficiency and profitability.

4. **Dashboard & Reporting**
   - Create an interactive Power BI dashboard to explore vendor performance.
   - Export the dashboard to PDF for sharing and reporting purposes.

## Tools & Technologies

- **Python**: pandas, sqlite3, logging
- **Jupyter Notebook**: Data exploration and analysis
- **Power BI**: Interactive dashboard and reporting
- **SQLite**: Database management

## Insights & Conclusions

- Top-performing vendors were identified based on Gross Profit, Profit Margin, and Sales-to-Purchase ratio.
- Vendors with higher Stock Turnover were flagged for potential inventory optimization.
- Actionable insights can guide procurement decisions, highlight areas for negotiation, and improve inventory efficiency.
- The workflow is modular and can be adapted for ongoing vendor performance monitoring.
