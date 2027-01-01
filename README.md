# MB1 Company Sales Analysis

![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square) ![Power Pivot](https://img.shields.io/badge/Power_Pivot-217346?style=flat-square) ![DAX](https://img.shields.io/badge/DAX-1F4E79?style=flat-square)

Excel dashboard built on a Power Pivot star schema: sales, profit, order status, products and cities for 2023.

![Dashboard preview](images/dashboard.png)

## Headline numbers

| Metric | Value |
| --- | --- |
| Net sales | $629.6M |
| Total profit | $86.6M |
| Delivered / cancelled / returned | 74.5% / 15.2% / 10.3% |

## Key insights

- Electronics brings 64% of profit.
- Alexandria ($30M) and Cairo ($28M) are the top cities by profit.
- Monthly sales stay between $46M and $58M, peaking in August.

## Tools

Excel · Power Query · Power Pivot · DAX · Pivot Tables · Slicers

## Repository structure

```text
├── data/raw/Customers.xlsx
├── data/raw/Orders.xlsx
├── data/raw/Order_Details.xlsx
├── data/raw/Products.xlsx
├── dashboard/MB1_Company.xlsx
├── images/dashboard.png
└── README.md
```

## How to open

Download the workbook and open it in Microsoft Excel (desktop). Slicers and the data model do not work fully in the web preview.

## Data model

Star schema with `Order_Details` as the fact table, linked to `Products`, `Orders`, `Customers` (through `Orders`) and a `Calendar` date table.

## Cleaning steps

- Fixed negative product prices.
- Filled missing customer values, and standardised `City` and `Gender`.
- Corrected the `Order_Date` and `Signup_Date` data types.
- Added `Revenue`, `Discount_Amount`, `Net_Sales` and `Profit`, counted for delivered orders.

---

**Mohab Ahmed** · Junior Data Analyst | Data Analysis Instructor | PL-300

[LinkedIn](https://www.linkedin.com/in/mohabhigazy) · [More projects](https://github.com/Mohab209)
