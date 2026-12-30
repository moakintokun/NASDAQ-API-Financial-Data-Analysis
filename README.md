# NASDAQ API Financial Data Analysis and EBITDA Margin Exploration

## Project Overview

This project demonstrates an end-to-end financial data acquisition, transformation and exploratory analysis workflow using Python and the NASDAQ Data Link API. It retrieves structured corporate financial data from the `MER/F1` data table, converts API responses into a Pandas DataFrame and prepares a focused dataset for financial analysis.

The analysis focuses on earnings before interest, taxes, depreciation and amortisation (EBITDA) margin as an indicator of operating profitability. It examines the distribution of margins, geographic differences and changes over time, while assessing the influence of extreme observations on descriptive statistics.

The project connects financial analysis with practical data engineering skills, including REST API integration, JSON parsing, data profiling, schema standardisation, data transformation and analytical visualisation.

## Business Problem

Financial data obtained from external APIs can contain complex schemas, inconsistent labels, missing values and extreme observations. Without appropriate preparation and validation, these issues can make profitability comparisons misleading.

This project explores how programmatically retrieved financial information can be transformed into a more interpretable dataset for financial analysts, business intelligence teams and researchers.

## Project Objectives

- Establish an authenticated connection to the NASDAQ Data Link API.
- Extract and structure 10,000 corporate financial records.
- Profile the dataset to understand its schema, data types and missing values.
- Select relevant analytical fields and standardise their names.
- Convert three-letter country codes into readable country names.
- Analyse EBITDA margin and investigate influential outliers.
- Compare margin distributions by country and explore historical trends.
- Communicate findings through clear statistical summaries and visualisations.

## Data Source and Dataset

| Attribute | Details |
| --- | --- |
| Source | NASDAQ Data Link API |
| Data table | MER/F1 |
| API endpoint | `https://data.nasdaq.com/api/v3/datatables/MER/F1.json` |
| Response format | JSON |
| Extracted records | 10,000 |
| Original columns | 32 |
| Selected analytical columns | 9 |
| Countries and territories represented | 21 |
| EBITDA margin observations | 302 before outlier exclusion |
| EBITDA margin reporting period | 31 December 2010 – 31 December 2015 |

The dataset contains financial measures and corporate metadata, including company identifiers, reporting dates, reporting frequencies, countries, regions, statement categories and financial indicators. Examples of indicators include EBITDA, EBITDA margin, return on equity, return on assets, net income, total revenue, current ratio and cash flow measures.

The notebook requests one page of up to 10,000 records; this is a sample, not a complete extraction of the source table. The figures above are based on the notebook's saved results.

## Technologies Used

| Tool | Purpose |
| --- | --- |
| Python | Data extraction, transformation and analysis |
| Jupyter Notebook | Interactive development and documentation |
| Requests | HTTP requests and API integration |
| JSON | Interpreting API response structures |
| Pandas | DataFrames, data profiling, filtering and aggregation |
| Pycountry | Country-code standardisation |
| Matplotlib | Histograms, box plots and time-series charts |
| Seaborn | Country-level statistical visualisation |
| GitHub | Project documentation and version control |

## Project Workflow

NASDAQ Data Link API → Authenticated REST request → JSON parsing → Pandas DataFrame → Data profiling and transformation → EBITDA margin filtering → Outlier assessment → Statistical analysis and visualisation

### 1. API Integration and Data Extraction

The notebook loads a local API configuration, constructs request parameters and submits an HTTP GET request with a 30-second timeout. The saved response returned HTTP status code 200, indicating a successful request. The response is then parsed into JSON, and the data records and column names are extracted from the response to construct a Pandas DataFrame.

### 2. Data Profiling and Transformation

The dataset is inspected using Pandas methods such as `shape`, `info()` and `head()`. The original schema contains 32 columns, including fields with missing values. Reporting dates are converted to a datetime format, and nine relevant variables are selected and renamed to make the analysis easier to interpret.

| Analytical field | Description |
| --- | --- |
| report_id | Financial report identifier |
| report_date | Financial reporting date |
| report_type | Reporting frequency/type, including annual and quarterly records |
| amount | Recorded value of the selected financial indicator |
| company_name | Company name |
| country | Country or territory associated with the company |
| region | Geographic region |
| indicator | Financial measure or ratio |
| statement | Financial statement or derived indicator category |

The Pycountry library is used to map ISO alpha-3 country codes into readable names. Frequency counts are also used to understand the geographic and indicator composition of the extracted sample.

### 3. Exploratory Data Analysis and Financial Indicator Selection

The project profiles the frequency of financial indicators and filters the dataset to records where the indicator is EBITDA Margin. EBITDA margin measures EBITDA relative to revenue, making it a useful metric for exploring operating profitability.

The filtered dataset contains 302 observations. Descriptive statistics and sorting by margin identify the spread of values and unusually large negative observations.

### 4. Outlier Assessment

Three observations associated with Immutep Ltd have extremely negative reported margins. The notebook excludes that company's observations to assess their effect on the sample distribution, leaving 299 records.

This is an exploratory sensitivity analysis rather than proof of a data error. The extreme values should be investigated against the original financial statements and indicator definitions before deciding whether they warrant permanent exclusion.

### 5. Financial Visualisation and Time-Series Analysis

The notebook produces four visualisations:

- **EBITDA margin histogram:** Shows the frequency distribution of margin observations after the exclusion.
- **Overall box plot:** Summarises the median, dispersion and remaining potential outliers.
- **Country-level box plot:** Compares the distribution of margins across countries represented in the filtered sample.
- **Time-series line chart:** Aggregates the average margin by reporting date and applies a four-observation rolling mean to smooth short-term variation.

## Key Findings

### Geographic coverage

The 10,000-record sample contains 21 countries and territories. The five largest groups by number of financial records are:

| Country or territory | Records | Share of sample |
| --- | ---: | ---: |
| United States | 1,659 | 16.59% |
| Cayman Islands | 1,556 | 15.56% |
| South Korea | 1,345 | 13.45% |
| United Kingdom | 1,139 | 11.39% |
| Italy | 1,130 | 11.30% |

These are counts of financial records, not counts of unique companies.

### EBITDA margin and the impact of extreme values

| Statistic | Before exclusion | After exclusion |
| --- | ---: | ---: |
| Observations | 302 | 299 |
| Mean | -338.84% | 17.25% |
| Median | 18.68% | 18.77% |
| Standard deviation | 5,079.09 percentage points | 17.09 percentage points |
| Minimum | -86,142.86% | -28.03% |
| Maximum | 54.79% | 54.79% |

The mean changed substantially following the exclusion of three extreme observations, whereas the median remained relatively stable. This illustrates how sensitive a simple average can be to extreme values and why robust descriptive statistics and data validation are important in financial analysis.

In the reduced sample, the middle 50% of observations lie approximately between 10.65% and 28.92%. These findings describe the retrieved historical sample; they should not be interpreted as present-day market performance or a market-wide profitability benchmark.

## Business Applications

- Financial research and profitability benchmarking.
- Monitoring operating performance across reporting periods.
- Exploratory analysis of corporate financial ratios.
- Preparing data for business intelligence dashboards.
- Developing repeatable API-based financial data ingestion workflows.
- Identifying potentially anomalous financial observations for investigation.

## Limitations and Future Enhancements

- Implement API pagination, retries and stronger error handling to support larger, reliable data extractions.
- Separate annual and quarterly reporting observations before time-series or cross-company comparisons.
- Validate indicator definitions, units and currency conventions before analysing additional financial measures.
- Perform duplicate checks, missing-value assessment and automated data quality tests.
- Investigate extreme margins using source financial statements; avoid excluding valid observations solely because they are unusual.
- Evaluate country-level sample sizes and company-level weighting before making geographic comparisons.
- Add a database destination, such as SQL Server or PostgreSQL, and automate ingestion and transformation.
- Develop a Power BI dashboard for reporting and monitoring.

The four-observation moving average is based on ordered reporting dates, not necessarily four calendar quarters. The project is an exploratory notebook, rather than a production pipeline or a forecasting model.

## Running the Project

1. Obtain your own API key and the necessary access permissions from NASDAQ Data Link.
2. Install the dependencies:

   ```bash
   pip install notebook requests pandas matplotlib seaborn pycountry
   ```

3. Create a local `config.py` file in the same directory as the notebook:

   ```python
   api_key = "YOUR_OWN_API_KEY"
   ```

4. Keep `config.py` out of version control and never print or publish API credentials.
5. Launch Jupyter Notebook and open the project's `.ipynb` file:

   ```bash
   jupyter notebook
   ```

6. Run the cells in order after correcting any outstanding notebook errors. A successful API response depends on your key, dataset permissions and network connectivity.

The source data is subject to its provider's access and usage terms. Do not redistribute raw records unless permitted.

## Conclusion

This project demonstrates the application of Python and API integration to corporate financial data analysis. It highlights the importance of data quality, meaningful transformations, careful financial interpretation and effective visualisation when converting raw financial information into useful analytical insights.

