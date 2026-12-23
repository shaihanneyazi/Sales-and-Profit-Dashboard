# Sales and Profit Dashboard

An interactive business intelligence dashboard built to track sales performance, order/record counts, regional distribution, category-wise demand, and profit-versus-sales trends across **2021–2024** and **Qtr 1–Qtr 4**.

## Dashboard Preview

<img width="914" height="504" alt="sales and profit dashboard" src="https://github.com/user-attachments/assets/7e144eb2-341c-4d56-83e6-8b16c2c308ff" />


## Key Metrics (Snapshot)

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Total Sales** | `1.93M` | Cumulative sales across the selected view |
| **Total Count** | `8,314` | Total recorded transactions / line items |
| **Profit vs. Product KPI** | `65.52` | Shown with goal indicator (`Goal: 65.52 (+0%)`) |
| **Time Coverage** | `2021 – 2024` | Filterable by Year (`2021`, `2022`, `2023`, `2024`) and Quarter (`Qtr 1`–`Qtr 4`) |
| **Geography** | `United States` | Interactive Bing map visual at the state level |

## Interactive Filters & Slicers

- **Year:** `2021`, `2022`, `2023`, `2024`
- **Quarter:** `Qtr 1`, `Qtr 2`, `Qtr 3`, `Qtr 4`
- **Customer Name:** Dropdown filter (`All` by default)
- **Product Name:** Dropdown filter (`All` by default)
- **Profit Metric:** Dropdown filter (`All` by default)

## Visual Breakdown

1. **Count of Quantity by Category (Donut Chart):**
   - **Office Supplies:** `5.02K` (`60.42%`) — largest share
   - **Furniture:** `1.76K` (`~21.1%`)
   - **Technology:** `1.53K` (`18.4%`)
2. **State Map (United States):** Displays geographic distribution using Microsoft Bing map integration with zoom controls.
3. **Count of Quantity by Sub-Category (Funnel Chart):** Ranks sub-categories from highest to lowest volume, led by **Binders** and **Paper**, followed by **Furnishings** (`0.80K`), **Phones**, **Storage** (`0.70K`), **Art**, **Accessories** (`0.63K`), **Chairs**, **Appliances** (`0.39K`), down to **Machines** and **Copiers**.
4. **Profit by Sales (Line / Trend Chart):** Tracks profit movement against sales volume up to the `20K+` range.
5. **Profit and Sales by Product Name (KPI & Sparkline):** Highlights the `65.52` benchmark alongside a dense product-level trend backdrop.

## Key Takeaways

- **Volume concentration:** Office Supplies accounts for roughly three-fifths (`60.42%`) of quantity volume, with Binders and Paper anchoring demand.
- **Multi-dimensional slicing:** Combining Year, Quarter, Customer Name, Product Name, and Profit Metric allows quick drill-downs from macro totals (`1.93M`) to individual product lines.
- **Visual polish note:** If publishing to recruiters, consider tightening a few minor visual details before final export—such as overlapping/clipped labels on the donut chart, formatting the `Profit by Sales` trendline so spikes are easier to read, and matching the exact report file format (`.pbix` or workbook) in the repo.
