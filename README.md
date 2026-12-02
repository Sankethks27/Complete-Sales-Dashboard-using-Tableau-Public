# 📊 Complete Sales Dashboard using Tableau Public

![Tableau](https://img.shields.io/badge/Tableau-Public-E97627?logo=tableau&logoColor=white)
![Data Visualization](https://img.shields.io/badge/Focus-Data%20Visualization-blue)
![Sales Analytics](https://img.shields.io/badge/Domain-Sales%20Analytics-green)

## 📌 Project Overview

This project presents a **Sales Performance Dashboard** built with **Tableau Public**. It brings together city-level and state-level revenue comparisons, a geographic view of orders, and an orders-versus-revenue scatter plot to explore how sales performance varies across locations in India.

The dashboard uses a CSV dataset with **35 cities** across five regions: North, South, East, West, and Central.

## 🖼️ Dashboard Preview

![Complete Sales Dashboard](Complete%20Sales%20Dashboard%20using%20Tableau%20Public/Complete%20Sales%20Dashboard%20using%20Tableau%20Public.png)

## 🎯 Project Objectives

- Compare revenue generation across cities and states.
- Visualize the geographic distribution of orders.
- Explore the relationship between order volume and revenue.
- Bring multiple worksheets together into a clear dashboard for business reporting.

## 🛠️ Tools & Technologies

| Tool | Purpose |
| --- | --- |
| **Tableau Public** | Building and publishing the dashboard |
| **CSV** | Source data for the analysis |
| **GitHub** | Project documentation and version control |

## 📂 Dataset

**Source file:** [`Data.csv`](Complete%20Sales%20Dashboard%20using%20Tableau%20Public/Data.csv)

| Field | Description |
| --- | --- |
| `City` | City associated with the sales record |
| `State` | State associated with the city |
| `Region` | Geographic grouping (North, South, East, West, Central) |
| `Revenue` | Revenue recorded for the city |
| `Orders` | Number of orders recorded for the city |

**Dataset scope:** 35 city records, five regions, and 5,100 total orders. Revenue is shown in the dataset's original units; the source does not explicitly specify a currency.

## 📈 Dashboard Visualizations

### 1. Revenue by City
A bar chart comparing revenue across individual cities to highlight differences in city-level sales performance.

### 2. Revenue by State
A bar chart showing aggregated revenue by state to support broader geographic comparisons.

### 3. Orders by City Map
A geographic visualization that displays order distribution by city, making location-based patterns easier to recognize.

### 4. Orders vs Revenue Scatter Plot
A scatter plot of orders against revenue that helps explore how these two measures relate. Tableau's **Aggregate Measures** option can be disabled to inspect individual records.

## 🔍 Key Insights from the Source Data

The following figures are calculated directly from the repository's `Data.csv` file, not estimated from the dashboard image.

| Metric | Value |
| --- | ---: |
| Total revenue | **19,630,000** |
| Total orders | **5,100** |
| Cities represented | **35** |
| Highest-revenue city | **Mumbai — 1,800,000** |
| Highest-order city | **Mumbai — 450 orders** |
| Highest-revenue region | **South — 5,440,000** |

**Regional performance:**

| Region | Revenue | Orders |
| --- | ---: | ---: |
| South | 5,440,000 | 1,415 |
| West | 5,090,000 | 1,295 |
| North | 4,990,000 | 1,300 |
| East | 2,500,000 | 660 |
| Central | 1,610,000 | 430 |

Mumbai, Bangalore, and Delhi are the three highest-revenue cities in the dataset. The South region contributes the most revenue and orders overall.

## ⚙️ Dashboard Development Workflow

1. **Connect data:** Import the CSV file into Tableau Public.
2. **Create revenue charts:** Place `Revenue` on Columns and `City` or `State` on Rows.
3. **Create the orders map:** Use the geographic `City` field and display `Orders` on the map.
4. **Build the scatter plot:** Place `Orders` on Columns and `Revenue` on Rows; adjust measure aggregation when inspecting individual records.
5. **Assemble the dashboard:** Add the four worksheets into one dashboard using horizontal and vertical containers for a structured layout.
6. **Publish and share:** Publish from Tableau to Tableau Public, where dashboards can be shared or embedded.

## 📁 Repository Structure

```text
Complete-Sales-Dashboard-using-Tableau-Public/
├── README.md
└── Complete Sales Dashboard using Tableau Public/
    ├── Book1.twb
    ├── Data.csv
    ├── Complete Sales Dashboard using Tableau Public.png
    └── Complete Sales Dashboard using Tableau Public.pdf
```

## 🚀 How to Explore the Project

1. Download or clone this repository:

   ```bash
   git clone https://github.com/Sankethks27/Complete-Sales-Dashboard-using-Tableau-Public.git
   ```

2. Open [`Book1.twb`](Complete%20Sales%20Dashboard%20using%20Tableau%20Public/Book1.twb) in a compatible version of Tableau.
3. If Tableau requests the source file, reconnect the workbook to [`Data.csv`](Complete%20Sales%20Dashboard%20using%20Tableau%20Public/Data.csv).
4. Explore the worksheets and the combined dashboard.
5. Refer to the [project PDF](Complete%20Sales%20Dashboard%20using%20Tableau%20Public/Complete%20Sales%20Dashboard%20using%20Tableau%20Public.pdf) for the documented build steps.

## 🧠 Skills Demonstrated

- Data visualization and dashboard design
- Geographic sales analysis
- Tableau worksheet creation
- Aggregation and comparative analysis
- Communicating sales performance through visual reporting

## 👤 Author

**Sanketh KS**  
GitHub: [@Sankethks27](https://github.com/Sankethks27)

---

⭐ If you find this project useful, consider starring the repository!

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---
