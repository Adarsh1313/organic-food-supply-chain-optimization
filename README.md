# Organic Food Supply Chain Optimization

> Minimize orchard-to-store distribution cost for an organic food network using linear programming over preparation-center capacity and store-demand constraints.

---

## Problem Statement

Food distribution networks need a cost-efficient way to route product from a central source through intermediate preparation centers to retail demand points. Without an optimization model, planners risk overusing high-cost lanes or underutilizing available capacity.

This project models a small organic food supply chain as a linear program that decides how much product should flow through each preparation center and on to each store while satisfying demand.

---

## Dataset

| Property | Detail |
|----------|--------|
| Source | Simulated dataset for an organic food supply chain scenario. |
| Size | Three preparation centers and four stores based on the optimization notebook outputs. |
| Key Features | Orchard-to-prep transport cost, prep cost, prep-center capacity, store demand, prep-to-store transport cost. |
| Target Variable | Optimal shipment quantities from orchard to preparation centers and from preparation centers to stores. |

---

## Methodology

The notebook formulates a linear programming model in both PuLP and AMPL. Decision variables represent orchard-to-center flow and center-to-store allocations. The objective minimizes total transport and processing cost subject to store-demand, preparation-capacity, and flow-balance constraints.

This approach fits the problem because the costs and constraints are linear, and the goal is to find the cheapest feasible allocation across a small distribution network.

---

## Results

The optimization reached a minimum total cost of 3,040.0, meaning the model found a feasible routing plan that meets all store demand while using the lowest-cost mix of preparation centers and outbound shipments available in the scenario.

<!-- Metrics source: notebook outputs -->

| Metric | Score | What It Means |
|--------|-------|---------------|
| Minimum Total Cost | 3040.0 | This is the least-cost feasible supply plan under the modeled capacities and demands. |
| Orchard to Center 3 Flow | 600 | Preparation center 3 handled the largest inbound volume in the optimal solution. |
| HealthyPantry via Center 2 | 400 | Store demand for HealthyPantry was served entirely from preparation center 2. |
| OrganicOrchard via Center 3 | 300 | OrganicOrchard demand was satisfied entirely from preparation center 3. |

---

## Key Findings

- The lowest-cost plan uses all three preparation centers rather than concentrating flow in one location.
- Center 3 absorbs the highest inbound volume, suggesting it is the most attractive blend of capacity and route cost in this scenario.
- The optimal solution creates clear store-center pairings for some outlets, which is useful for operational planning.

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.x | Core analysis language |
| pandas | Excel data ingestion |
| PuLP | Linear programming model in Python |
| AMPL | Algebraic optimization model formulation |

---

## How to Run

```bash
git clone https://github.com/Adarsh1313/organic-food-supply-chain-optimization
cd organic-food-supply-chain-optimization
pip install -r requirements.txt
jupyter notebook organic_food_supply_chain_optimization.ipynb
```

---

## Future Scope

- Add store-service or freshness constraints to reflect delivery windows.
- Extend the model to multi-period planning with inventory carryover.
- Compare the deterministic plan against stochastic demand scenarios.
