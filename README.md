# Australia's Transition to Electric and Hybrid Vehicles

### An Analysis of Sales and Registration Trends

A Python data analysis project exploring how Australia's vehicle market has changed as electric and hybrid vehicles have become more popular.

I was interested in finding out how quickly the Australian automotive market is actually changing, particularly with ongoing discussion about the future of petrol-powered cars. To explore this, I analysed **new vehicle sales from 2021 to 2025** and **vehicle registrations from 2024 to 2026** using publicly available Australian data.

**[View the full Python analysis](./ZZEN9021project.ipynb)**

## Tools used

- **Python** — data analysis
- **pandas** — data cleaning, validation, grouping and calculations
- **Matplotlib** — charts and data visualisation
- **Jupyter Notebook** — analysis, results and explanations

## Questions explored

1. How have vehicle sales and market shares changed across different fuel types between 2021 and 2025?
2. Which fuel types experienced the largest year-over-year growth or decline?
3. Have battery electric vehicles (BEVs) outsold petrol vehicles in any month? If not, how close have they come?
4. Which Australian states and territories experienced the strongest growth in EV registrations between 2024 and 2026?
5. How have EV registrations changed across different manufacturers?

## Data sources

| Dataset | Period analysed | Purpose |
| --- | --- | --- |
| [LeRaffl — BEV Trajectory Gallery: Australia](https://leraffl.github.io/LeRaffl-Gallery/sources/australia.html) | Monthly vehicle sales, 2021–2025 | Compare new vehicle sales and market shares by fuel type |
| [BITRE — *Road vehicles, Australia, January 2026*](https://www.bitre.gov.au/resource/roads-vehicles/road-vehicles-australia-january-2026) | Vehicle registrations, 2024–2026 | Compare EV registrations by state/territory (Table 5) and manufacturer (Table 10) |

The Australian sales dataset is compiled by LeRaffl and draws primarily on Federal Chamber of Automotive Industries (FCAI) VFACTS data. The original CSV is available [here](https://github.com/LeRaffl/LeRaffl-Gallery/blob/master/data/Australia.csv).

**Important:** Sales and registrations measure different things. New vehicle sales show vehicles sold during a period, while registration figures describe vehicles registered at a point in time. I analysed them separately rather than treating them as directly interchangeable.

## Data cleaning and analysis

Before exploring the results, I inspected the datasets for missing values, duplicated records and inconsistencies.

Some of the main steps included:

- Filtering the sales dataset to monthly records for **January 2021–December 2025**.
- Removing an unused column and validating monthly sales totals.
- Restructuring the BITRE Excel tables into a format suitable for analysis, including state/territory headings and manufacturer data.
- Checking and converting data types before calculating changes over time.
- Calculating annual sales, market shares, year-over-year growth and changes in registrations.
- Creating six charts with Matplotlib to compare trends and communicate the findings.

## Key findings

### 1. Electric and hybrid vehicles gained market share

Between 2021 and 2025:

- **Petrol** vehicle market share decreased from **56.77% to 39.76%**.
- **BEV** market share increased from **1.69% to 8.63%**.
- **HEV** market share increased from **7.06% to 16.65%**.

Petrol and diesel vehicles still accounted for the majority of new vehicle sales in 2025.

### 2. Growth rates varied across fuel types

BEV sales grew by **147.28% in 2023**, but growth slowed to **4.22% in 2024**. PHEV sales increased by **133.43% in 2025**, while petrol sales fell by **10.46%** compared with the previous year.

### 3. Petrol vehicles continued to outsell BEVs

BEV monthly sales did not exceed petrol vehicle sales in any month between 2021 and 2025.

**December 2025** was the closest month in relative terms: **10,384 BEVs** compared with **34,599 petrol vehicles**. BEV sales were **30.01%** of petrol sales that month.

### 4. EV registrations increased across Australia

Every Australian state and territory recorded growth in BEV/FCEV registrations between 2024 and 2026.

- **Victoria** recorded the highest percentage growth: **136.70%**.
- **Tasmania** recorded the lowest percentage growth: **88.53%**, which was still a substantial increase.

### 5. Tesla led registrations, while other manufacturers grew quickly

Tesla remained the most-registered EV manufacturer in the dataset, with an increase of **65,608 registered vehicles** between 2024 and 2026.

BYD registrations increased from **16,013 to 56,665** (**253.87% growth**). Ora had the largest percentage growth among the top 15 manufacturers (**324.96%**), although from a much smaller starting number.

## Visualisations

The notebook contains six charts:

1. Annual vehicle sales by fuel type (2021–2025)
2. Annual market share by fuel type (2021–2025)
3. Year-over-year vehicle sales growth by fuel type (2022–2025)
4. Monthly BEV and petrol vehicle sales (2021–2025)
5. EV registration growth by state and territory (2024–2026)
6. EV registrations by manufacturer (2024–2026)

## Running the project

1. Download or clone the repository.
2. Install the Python packages used in the analysis:

   ```bash
   pip install pandas matplotlib openpyxl jupyter
   ```

3. Make sure the original datasets are available at the paths used by the notebook:

   ```text
   datasets/Australia.csv
   datasets/bitre-road-vehicles-australia-january-2026.xlsx
   ```

4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open the project's `.ipynb` notebook and run the cells from top to bottom.

If you have downloaded the datasets yourself, keep the original filenames or update the notebook's file paths to match.

## Limitations and further research

This analysis describes the trends within the periods covered by the datasets. It does not establish the causes of changes in vehicle purchasing behaviour or predict future EV adoption.

One important distinction is that BITRE's Table 5 groups **BEVs and fuel cell electric vehicles (FCEVs)** together, whereas the vehicle sales data reports BEVs separately. The registration results also relate to the registered vehicle fleet, not new sales.

Further research could explore how vehicle prices, government policies and charging infrastructure influence purchasing decisions, or revisit these trends as more recent data becomes available.

## About this project

Completed as part of **ZZEN9021 — Principles of Programming**, Graduate Certificate in Data Science, **UNSW** (2026).

This project gave me an opportunity to practise cleaning real-world datasets, validating results, comparing trends and communicating findings through clear visualisations.
