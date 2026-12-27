# FreshMart data warehouse design

A design for a case-study supermarket chain whose data sat in nine separate systems. This is a design project, not a built warehouse.

## Star schema (8 of 11 dimensions)

```mermaid
erDiagram
    DIM_DATE ||--o{ FACT_SALES : ""
    DIM_PRODUCT ||--o{ FACT_SALES : ""
    DIM_STORE ||--o{ FACT_SALES : ""
    DIM_CUSTOMER ||--o{ FACT_SALES : ""
    DIM_CHANNEL ||--o{ FACT_SALES : ""
    DIM_PROMOTION ||--o{ FACT_SALES : ""
    DIM_SUPPLIER ||--o{ FACT_SALES : ""
    DIM_FULFILMENT ||--o{ FACT_SALES : ""
```

## Main decisions

| Decision | Why |
|---|---|
| One row per product line in each transaction | Totals can't show promotion profit or cannibalisation |
| Keep history on customer segment (SCD Type 2) | Old campaigns are judged on who the customer was then |
| Refresh speed set by business urgency | Not every system needs to be near real time |
| Role-based access with row-level security | Store profit and supplier costs are sensitive |

## What I learned

A warehouse doesn't fix bad definitions. If systems treat cancellations or GST differently, it repeats the confusion at a larger scale.
