# Supermarket dashboards in Power BI

Three dashboards for a case-study supermarket with branches in Melbourne, Sydney and Brisbane, using 2019 data.

**Team of three. I built the HR dashboard.**

## HR dashboard (my part)

![HR dashboard](images/hr.jpg)

**The problem:** the HR manager needed help with rosters, but the data had no shift or workload records, only basic employee details.

**The approach:** I used stand-ins, and we stated them as assumptions in the report.

| Question | Stand-in used |
|---|---|
| When are stores busy? | Number of invoices by time of day |
| Which departments carry the most work? | Items sold per product line |
| How does service compare? | Average customer rating by branch |

**The recommendation:** staggered shifts to cover 1-2pm and 6-8pm.

**Limits**
- The time chart plots individual times. Grouping by hour would make the peaks easier to read.
- Branch ratings run from 6.8 to 7.0, too close to say one branch is worse.

## Data model

One sales fact table linked to date, product, branch, customer and payment dimensions, plus an employee table.

![Data model](images/model.jpg)

## Team dashboards

![Finance dashboard](images/finance.jpg)
![Sales dashboard](images/sales.jpg)

**Note on margin:** in this dataset gross income equals the 5% tax, so the margin is the same on every sale. It should not be read as real profitability.

## Data

[Super Market Sales, Kaggle](https://www.kaggle.com/datasets/akashbommidi/super-market-sales/data), adapted for the project.
