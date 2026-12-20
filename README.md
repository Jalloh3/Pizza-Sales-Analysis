# Pizza Place Sales Analysis

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-analysis-150458?logo=pandas&logoColor=white)

A year of sales from a pizza restaurant (2015): **21,350 orders, 48,620 order lines and 49,574 pizzas**, joined from four tables to answer a manager's questions: *when are we busiest, what sells, what earns the most, and what should we change?*

**Notebook:** [`notebooks/pizza_sales_analysis.ipynb`](notebooks/pizza_sales_analysis.ipynb)

## Key results

| Metric | Value |
|---|---:|
| Total revenue | **$817,860** |
| Orders | 21,350 |
| Pizzas sold | 49,574 |
| Average order value | **$38.31** |
| Pizza types on the menu | 32 |

## Findings

**1. Two daily rush hours.** Orders peak at lunch (12:00–13:59) and in the early evening (17:00–18:59). These four hours account for **45% of all orders**.

![Sales by hour](figures/01_sales_by_hour.png)

**2. Friday is the best day, Sunday the weakest.** Friday brings in $136,074 and Sunday $99,204. Monthly revenue is steady, ranging only from $64,028 (October) to $72,558 (July), so there is no strong seasonality.

![Weekday and month](figures/02_weekday_and_month.png)

**3. Chicken pizzas earn the most, and Large is the main size.** The Thai Chicken, Barbecue Chicken and California Chicken pizzas are the top three by revenue. The Classic Deluxe sells the most units. Large pizzas bring in **46%** of revenue, while XL and XXL together bring in only **1.8%**.

![Products and categories](figures/03_products_and_categories.png)

**4. Lunch orders are the largest regular orders**, at about $43–44 against a $38 average, which suggests group or office orders.

## Recommendations

- **Staff and prepare for the two peaks** (12–2 pm and 5–7 pm).
- **Use quiet capacity:** Sunday and mid-afternoon (3–4 pm) promotions.
- **Simplify the menu edges:** review XXL and the lowest sellers (for example the Brie Carre, 490 pizzas a year), after checking cost and margin data, which this dataset does not include.
- **Lift the average order** with combos at peak times.

## Method

1. **Load and validate** the four tables: required columns, unique keys, no duplicates, no missing values, positive quantities and prices.
2. **Join** order lines to pizzas, pizza types and orders, with many-to-one checks so no row is duplicated or lost.
3. **Build features:** revenue = price × quantity, plus hour, weekday and month.
4. **Analyse** volume and revenue by time, product, category and size, and **average order value calculated per order** rather than per line.
5. **Summarise** findings and recommendations, generated from the results so the text always matches the numbers.

## Run it

```bash
pip install -r requirements.txt
# download the dataset into data/ (see data/README.md)
jupyter notebook notebooks/pizza_sales_analysis.ipynb
```

## Repository structure

```
notebooks/pizza_sales_analysis.ipynb   analysis with outputs
data/                                  data dictionary and download instructions
figures/                               charts used above
archive/                               original Colab notebook (first version)
```

## Limitations

The dataset has list prices only: no costs, discounts, customers or marketing data. So the analysis describes *what* sold and *when*, not profit or *why*.

## Author

**Mohamed Lamarana Jalloh**, Public Health & Data Analyst
[Portfolio](https://jalloh-m-l-portfolio.web.app) · [LinkedIn](https://www.linkedin.com/in/jalloh-mohamed-l-97b1bb1a6/) · [Email](mailto:jallohmohamedlamarana3@gmail.com)

## Copyright

© 2026 Mohamed Lamarana Jalloh. **All rights reserved.** This project is public for viewing only. You may read it and link to it, but you may not copy, reuse or submit any part of it without my written permission. See [LICENSE](LICENSE). The dataset is not covered by this notice: the Pizza Place Sales dataset (Maven Analytics Data Playground) belongs to its publisher and stays under its own terms.
