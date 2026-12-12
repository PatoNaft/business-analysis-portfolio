<div align="center">

# Data Analytics & Business Intelligence

### Commercial Analysis · Sales Performance · SQL · Data Modelling · Power BI

[![Portfolio](https://img.shields.io/badge/Portfolio-Data%20%26%20BI-239B72?style=for-the-badge)](https://github.com/PatoNaft/business-analysis-portfolio/tree/main/04-data-and-business-intelligence)
[![Sales Analysis](https://img.shields.io/badge/Project-Sales%20Management-239B72?style=for-the-badge)](https://patrickprojectportofolio.wordpress.com/data-analyst-project-sales-management/)

**Turning business data into commercial insight, performance visibility and better-informed decisions.**

</div>

## Project preview

**Sales Management & Performance Analysis — SQL Server + Power BI**

[Open the original project preview, including the Power BI report screenshots](https://patrickprojectportofolio.wordpress.com/data-analyst-project-sales-management/)

**Quick navigation:** [Business context](#business-context) · [Analytical workflow](#analytical-workflow) · [SQL preparation](#data-preparation-and-sql) · [Data model](#data-model) · [Power BI report](#power-bi-dashboard) · [Tools](#tools-and-techniques) · [Contact](#contact)

The report is organised into three pages:

| Sales Overview | Customer Details | Product Details |
|---|---|---|
| Executive sales KPIs, budget comparison, customer/product rankings and geography. | Customer-level sales and monthly customer performance. | Product category, subcategory and monthly product performance. |

**Quick navigation:** [Business context](#business-context) · [Analytical workflow](#analytical-workflow) · [SQL preparation](#data-preparation-and-sql) · [Data model](#data-model) · [Power BI report](#power-bi-dashboard) · [Tools](#tools-and-techniques)

---

---

## Overview

This portfolio area brings together selected work in data analytics and business intelligence. It complements my Business Analysis work by showing how I use data to investigate business performance, define meaningful measures, prepare analytical datasets, build reporting views and communicate findings in a way that supports decisions.

My wider professional background spans data analysis, market research, commercial strategy and business consulting. I bring that commercial perspective to analytical work: the objective is not simply to produce a dashboard, but to answer the business questions behind it.

## Featured project — Sales Management & Performance Analysis

**A sales analytics project using SQL and Power BI to develop a structured view of internet sales performance against budget, with analysis by customer, product, category, time and geography.**

[View the original Sales Management project page](https://patrickprojectportofolio.wordpress.com/data-analyst-project-sales-management/)

### Business context

The work was framed around the information needs of sales management and sales representatives. The requirements captured in the project include:

| Business role | Information need | Intended business value |
|---|---|---|
| Sales Manager | Dashboard overview of internet sales | Monitor sales performance and identify which customers and products contribute most. |
| Sales Representative | Internet sales by customer | Understand customer purchasing patterns and support more focused follow-up. |
| Sales Representative | Internet sales by product | Identify products with stronger sales performance. |
| Sales Management | Sales performance against budget | Review actual sales alongside budget measures and identify performance variances. |

The acceptance criteria described a Power BI dashboard with daily data refresh, customer-level filtering, product-level filtering and budget comparison visuals. These are the documented requirements; this README does not imply that every refresh or operational deployment condition was independently validated.

### Analytical workflow

The project demonstrates a sequence from business need to reporting output:

1. **Translate business requests into user stories** — documented the information required by sales management and sales representatives, the value expected and the acceptance criteria.
2. **Prepare source data with SQL** — queried and transformed data from the AdventureWorksDW2019 database and incorporated a sales budget supplied in Excel.
3. **Build analytical tables** — prepared calendar, customer and product dimensions, an Internet Sales fact table and a Budget fact table.
4. **Create the data model** — connected the dimensions to the relevant fact tables in Power BI to support analysis across time, customers and products.
5. **Develop the Power BI report** — presented sales KPIs, customer and product rankings, product-category mix, sales-versus-budget trends and sales by customer city.

### Data preparation and SQL

SQL was used to prepare the analytical structures shown in the project evidence:

| Table | Role in the model | Preparation evidenced |
|---|---|---|
| `Dim_Calendar` | Date dimension | Selected calendar attributes including date, day, month, quarter and year. |
| `Dim_Customers` | Customer dimension | Selected customer attributes, created a combined customer name, translated gender codes and joined customer city from geography. |
| `Dim_Products` | Product dimension | Selected product attributes and joined product subcategory and category descriptions. |
| `Fact_InternetSales` | Sales fact | Selected product, order, due, ship and customer keys, sales order number and sales amount. |
| `Fact_Budget` | Budget fact | Incorporated the sales budget supplied in Excel for comparison with sales. |

The SQL examples use the AdventureWorksDW2019 database. The Internet Sales query shown in the project applies a rolling two-year order-date filter. The customer and product queries also show attribute selection, joins, aliases and data preparation for reporting.

### Data model

The Power BI model shown in the project contains three principal dimensions — Calendar, Customers and Products — linked to the Internet Sales fact table. A separate Budget fact table supports budget comparison.

This dimensional structure allows the report to analyse sales across common business perspectives rather than relying on a single flat extract.

### Power BI dashboard

The report is organised into three interactive pages, each serving a distinct analytical purpose. The screenshots supplied for this portfolio show the report pages in Power BI Desktop.

#### Page 1 — Sales Overview

The executive-style overview brings together the headline sales measure and supporting performance visuals:

- **Sales KPI and budget context:** headline sales value displayed alongside the budget measure.
- **Sales by customer:** ranked customer contribution to sales.
- **Sales by product:** ranked product performance.
- **Sales by product category:** category mix, with the report distinguishing Bikes, Accessories and Clothing.
- **Sales versus budget:** monthly trend comparison of sales and budget values.
- **Sales by customer city:** geographical distribution of customer sales.
- **Slicers:** year, month, customer city, product subcategory, category and product name.

This page is designed to help a sales manager scan overall performance, compare sales with budget and identify customers, products and locations that warrant closer attention.

#### Page 2 — Customer Details

The customer page moves from the overall picture to customer-level analysis. It retains the shared year/month and business filters and presents:

- Sales by customer, allowing comparison of individual customer contributions.
- Sales by product category, showing the category mix associated with the selected context.
- A customer-by-month matrix, with monthly sales and a total for each customer.
- Budget and sales context to support performance review.

This view supports questions such as which customers contribute most, how their purchasing varies over the year and where sales representatives may want to focus customer follow-up.

#### Page 3 — Product Details

The product page shifts the analysis to product and subcategory performance. It includes:

- Sales by product category.
- Sales by subcategory, including the displayed comparison between Mountain Bikes and Road Bikes.
- A product subcategory-by-month matrix, with monthly values and totals.
- Shared year/month and customer/geography/product filters.

This view helps users compare product groups, examine sales patterns over time and identify stronger-performing categories and subcategories.

#### Dashboard values and interpretation

The screenshots show a headline KPI value of **21,100,000** and a budget figure displayed alongside it. The report also displays monthly sales values and customer/product totals. These are values visible in the illustrated report, not independently verified financial results or claims of business impact. The dashboard's displayed figures should be interpreted in the context of its selected filters and underlying sample/training dataset.

### Tools and techniques

- **SQL Server / T-SQL:** querying, selecting, joining and transforming source data.
- **Power BI:** data modelling, measures, report design and interactive visualisation.
- **Excel:** source sales-budget workbook.
- **Dimensional modelling:** calendar, customer and product dimensions with sales and budget fact tables.
- **Business analysis:** user stories, business value statements and acceptance criteria.

### Evidence and project materials

The original project page contains the presentation screenshots and supporting explanations:

- [Original project page — Sales Management](https://patrickprojectportofolio.wordpress.com/data-analyst-project-sales-management/)
- [SQL and Power BI Sales Analysis repository](https://github.com/PatoNaft/DataAnalystProjectFromScratch_PBI_SQL_SalesAnalysis)

The technical repository is a separate supporting resource. Its ownership, source history and contents should be considered when interpreting individual files; the project is presented here based on the work and evidence visible in the portfolio materials.

---

## Other data and analytics projects

| Project | Focus | Repository |
|---|---|---|
| Sales Dashboard | Sales tracking and dashboard visualisation; repository is a fork | [View project](https://github.com/PatoNaft/sales-dashboard) |
| Commodity Trading Data Project | Data and analytics in a commodity-trading context | [View project](https://github.com/PatoNaft/JP-Morgan-Commodity-Trading-Data-Project) |
| Airbnb Amsterdam | Exploratory analysis using Amsterdam Airbnb data and Python/NumPy | [View project](https://github.com/PatoNaft/AirBnB-Amsterdam) |
| Takwimu | Data-focused web project | [View project](https://github.com/PatoNaft/takwimu) |
| Insurance Charges Analysis | Repository created for an insurance-cost analysis project; content should be added before treating it as a complete case study | [View repository](https://github.com/PatoNaft/-Insurance-Charges-Analysis_Patrick-Ogangah) |

## Analytical capabilities demonstrated

- Translating business information needs into user stories and acceptance criteria.
- Sales and commercial performance analysis.
- SQL querying, joins and preparation of analytical datasets.
- Data modelling using dimension and fact tables.
- Power BI report development and dashboard communication.
- KPI, customer, product, category and budget reporting.
- Exploratory analysis and interpretation of business performance.
- Connecting analytical outputs to practical business questions and decisions.

## How to review the work

For each project, the aim is to make the following clear:

1. **Business question:** what decision or performance issue was being investigated?
2. **Data:** what sources and measures were used?
3. **Method:** what preparation, modelling and analysis took place?
4. **Output:** what report, dashboard, code or analytical artefact was produced?
5. **Insight:** what did the analysis show?
6. **Business implication:** how could the findings inform an action or decision?
7. **Limitations:** what assumptions, data-quality issues or evidence gaps should a reader understand?

## Evidence and attribution

Project descriptions distinguish between portfolio presentation pages, technical learning/reference repositories and work for which direct delivery responsibility can be evidenced. Forked repositories are identified as such. No unverified financial impact, performance improvement or business outcome is claimed.

---

## Contact

- **Email:** [patrick_ogangah@outlook.com](mailto:patrick_ogangah@outlook.com)
- **LinkedIn:** [linkedin.com/in/patrick-ogangah](https://www.linkedin.com/in/patrick-ogangah/)
- **GitHub:** [github.com/PatoNaft](https://github.com/PatoNaft)

---

<div align="center">

**Data should do more than describe what happened. It should help explain why it happened and what the business can do next.**

</div>
