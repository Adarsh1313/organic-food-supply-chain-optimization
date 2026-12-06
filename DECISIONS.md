# Decisions

The modelling choices behind the notebook, and why.

## The model

- **Linear program over a heuristic**, because every cost and limit is linear. The solver then proves the answer is the cheapest possible, not just a good one.
- **Two sets of flows (orchard to center, center to store)** instead of one orchard-to-store figure, because the centers are where capacity and prep cost live.
- **Inbound transport and prep cost added into one per-unit cost at each center**, because both are paid on every unit that passes through.
- **Flow balance as an equality (in equals out)**, because a prep center holds no stock in this scenario.
- **Demand as "at least", capacity as "at most"**, so the model can never under-supply a store or overload a center. Here demand is met exactly, since extra volume only adds cost.
- **Continuous quantities over whole units**, because produce is shipped by weight and the solution came out whole anyway.

## Tools

- **PuLP for the main model.** It reads straight from pandas dictionaries.
- **The same model again in AMPL, solved with CBC**, as a cross-check. Both return 3,040.
- **Excel workbook for the data**, one sheet per table, so a planner can change a cost and re-run.

## What the model leaves out

- **One period, no inventory.** Carry-over between weeks would need time-indexed variables.
- **Demand is known.** A stochastic version would test how robust the plan is.
- **No freshness or delivery-window limits.** These would be extra constraints on the lanes.
