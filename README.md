# Make-or-Buy Decision Analytics

**Supply Chain Analytics | Strategic Sourcing | Cost Optimization | Power BI**

## 1. Project Overview

A scenario-based supply chain analytics solution designed to optimize sourcing decisions by comparing supplier quotations with internal manufacturing costs across projected production volumes.

The solution integrates supplier pricing, quality yield rates, non-recurring expenses, manufacturing capacity, and capital investment requirements to support data-driven Make-or-Buy recommendations.

## 2. Dashboard Preview

### Supplier Quotation Analysis

![Supplier Quotation Analysis](./03_screenshots/02_quote_compare.png)

### Projected Volume Analysis

![Projected Volume Analysis](./03_screenshots/03_volume_projection.png)

### Make-or-Buy Decision Analysis

![Make-or-Buy Decision Analysis](./03_screenshots/04_buy_or_make_decision.png)

**[View Full Report Showcase](./02_showcase/) | [Download Power BI Report](./01_powerbi/)**

## 3. Business Objectives

| Objective | Business Questions |
|---|---|
| Supplier Evaluation | Which supplier offers the lowest total cost at different quoted volumes? |
| Demand Projection | How does projected production volume affect supplier selection and total sourcing costs? |
| Capacity Planning | What additional manufacturing capacity, equipment, and capital investment are required? |
| Make-or-Buy Decision | Should the business manufacture internally or outsource to a supplier? |
| Cost Optimization | What is the potential cost avoidance from the recommended sourcing decision? |

## 4. Key Business Insights & Decision Support

### Illustrative Make-or-Buy Scenario

**Part Number:** P0604 | **Projected Volume:** 50,000 units

| Scenario | Total Cost |
|---|---:|
| Buy — Lowest-cost supplier | $2,120,028.50 |
| Make — Internal manufacturing | $320,450.00 |
| Potential Cost Avoidance | $1,799,578.50 |
| Potential Cost Reduction | 84.89% |
| Recommended Decision | **MAKE** |

The internal manufacturing scenario includes:

- Additional machine requirements: 47 units.
- Required capital investment: $235,000.
- Extended manufacturing cost: $85,450.

The analysis demonstrates how integrating supplier costs, quality yield rates, manufacturing capacity, and capital requirements can support more informed sourcing decisions.

## 5. Technical Highlights

**Tools:** Microsoft Power BI · Power Query · DAX · GitHub

- Dynamic scenario simulation from 1,000 to 100,000 units.
- Volume-based supplier quotation eligibility.
- Yield-adjusted supplier cost calculations.
- Non-recurring expense and manufacturing cost analysis.
- Manufacturing capacity and capital requirement calculations.
- Dynamic Make-or-Buy recommendations and cost avoidance calculations.
- DAX calculation documentation for analytical transparency.

**Decision workflow:**

Supplier Quotations & Internal Resources → Demand Projection → Cost & Capacity Evaluation → Make-or-Buy Recommendation

**Data Modelling:**

![Data Modelling](./06_documentation/data_model.png)

## 6. Project Resources

| Resource | Description |
|---|---|
| [Power BI](./01_powerbi/) | Interactive report and semantic model |
| [Showcase](./02_showcase/) | Full dashboard presentation |
| [Screenshots](./03_screenshots/) | Dashboard previews |
| [Scripts](./04_scripts/) | DAX definitions and analytical logic |
| [Data](./05_data/) | Illustrative input datasets |
| [Documentation](./06_documentation/) | Decision framework, calculations, and methodology |

### Data Source & Acknowledgements

This project is an anonymized business case study using dummy data, including supplier quotations, quality yield rates, projected demand, and internal manufacturing resources.

The data is used to demonstrate a practical supply chain decision-support methodology without disclosing confidential business information.

### Disclaimer

This project is developed for educational and professional portfolio purposes. Recommendations are evaluated at the individual part level under defined volume, yield, and capacity assumptions. Production timelines and implementation feasibility require separate assessment.

All projected cost avoidance figures are illustrative and do not represent realized business savings.

---

*Transforming supply chain data into actionable sourcing and manufacturing decisions.*