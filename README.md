# Production Planning Optimization

## Overview

This project uses Mixed-Integer Linear Programming (MILP) to determine optimal production quantities across a portfolio of products while operating under budget, demand, and capacity constraints.

The model maximizes total profit while satisfying minimum order requirements, supplier production limits, and working capital restrictions.

In addition to generating an optimal production plan, the model uses LP relaxation and shadow price analysis to quantify the economic impact of production and procurement constraints.

---

## Business Problem

Production planners often face competing constraints:

* Limited working capital
* Supplier capacity limits
* Minimum order requirements
* Different profit margins across products

Given these constraints, which products should be prioritized and in what quantities should they be produced to maximize profit?

---

## Dataset

Supply chain dataset containing SKUs with:

* Product pricing
* Manufacturing costs
* Shipping costs
* Production capacity
* Order quantities
* Supplier information
* Inventory and logistics attributes

---

## Methodology

The optimization model was built using Python and PuLP.

### Objective

Maximize total gross profit:

Profit = Revenue − Manufacturing Costs − Shipping Costs

### Constraints

* Minimum order quantities must be satisfied
* Production cannot exceed available capacity
* Total manufacturing and shipping spend cannot exceed the working capital budget
* Production quantities are restricted to integer values

After solving the integer model, an LP relaxation was used to extract shadow prices and evaluate the economic impact of individual constraints.

---

## Key Outputs

* Optimal production plan by SKU
* Profit contribution analysis
* Identification of unprofitable SKUs forced by business constraints
* Pareto analysis of profit concentration
* Shadow price analysis for capacity and contract constraints

---

## Technologies

* Python
* Pandas
* PuLP
* Matplotlib
* Seaborn

---

## Visualizations

### Top Profit-Contributing SKUs

![Top Profit Drivers](portfolio_top_profit.png)

Highlights the products contributing the largest share of total optimized profit, helping identify where production capacity generates the highest financial return.

### Constraint Economics

![Economic Impact](executive_economic_impact.png)

Uses shadow prices from the LP relaxation to quantify the financial impact of production and procurement constraints, identifying bottlenecks and potentially costly business requirements.

### Production Efficiency Analysis

![Efficiency Scatter](portfolio_efficiency_scatter.png)

Compares profitability and production decisions across SKUs to identify high-value products and operational trade-offs.

---

## Repository Structure

```text
optimal_production_plan.ipynb
supply_chain_data.csv
optimal_production_plan.csv
economic_impact_report.csv
portfolio_top_profit.png
portfolio_top_losses.png
portfolio_efficiency_scatter.png
executive_economic_impact.png
