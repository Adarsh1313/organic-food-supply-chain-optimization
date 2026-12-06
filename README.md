# Organic Food Supply Chain Optimization

*How should produce move from one orchard to four stores at the lowest cost?*

> Four stores are waiting on apples. Three prep centers can wash and pack them, but each one costs a different amount to reach, and none can take everything.

I set this up as a small linear program: which centers should handle how much, and who should each one serve? The cheapest plan costs **3,040** and meets every store's demand.

![The optimal plan: orchard to three prep centers to four stores, line width showing units shipped](docs/assets/optimal-plan.svg)

## Why I built it

Routing sounds easy until the numbers disagree. The center closest to the orchard is also the smallest. The center with the most room is the most expensive to feed.

I wanted to see whether a model would pick the plan I would guess, or something less obvious. It picked something less obvious.

## What I found

- **The cheapest plan costs 3,040.** It ships 1,400 units and meets all four stores' demand exactly.
- **Cheap centers fill up first.** Center 1 (0.60 per unit inbound) and center 2 (1.20) both run at full capacity. Center 3 is the dearest to feed (1.80), yet it handles the most, 600 units, because it has the cheapest lane to one store and the room for the rest.
- **Each store gets a partner where it pays off.** OrganicOrchard is served only from center 3. HealthyPantry only from center 2. FreshLocal is split across all three.
- **Naive plans cost more.** Splitting every store's demand across the centers by capacity costs 3,440, so the model saves about 400 (11.6%). Sending each store down its cheapest last-mile lane first costs 3,090: close, but still 50 more. These two baselines are my own comparison, worked out by hand from the same data, not notebook output.

## How it's built

Python with pandas and PuLP, and the same model written again in AMPL as a cross-check. Both solvers agree on 3,040.

- **Two decision sets:** how much goes from the orchard to each center, and how much goes from each center to each store.
- **Cost:** inbound transport plus prep cost per unit at each center, plus the last-mile cost per lane.
- **Constraints:** every store's demand is met, no center exceeds its capacity, and what enters a center equals what leaves it.
- **Data:** three centers, four stores, twelve lanes, in [one Excel workbook](organic_food_supply_chain_data.xlsx). It is a simulated scenario, not a real company's figures.

The reasoning behind each modelling choice: [DECISIONS.md](DECISIONS.md). The write-up is in [project_report.pdf](project_report.pdf).

## Run it yourself

```bash
git clone https://github.com/Adarsh1313/organic-food-supply-chain-optimization
cd organic-food-supply-chain-optimization
pip install -r requirements.txt
jupyter notebook organic_food_supply_chain_optimization.ipynb
```

The notebook was written in Google Colab. Outside Colab, skip the `google.colab` and Drive lines and set `file_path` to `organic_food_supply_chain_data.xlsx`. The PuLP section then prints a total cost of 3040.0. The AMPL section needs `amplpy` and a solver such as CBC.

<details>
<summary><b>What the workbook holds</b></summary>

| Sheet | Columns |
|---|---|
| `PrepCenters` | center, orchard-to-center transport cost, prep cost, capacity |
| `StoresDemand` | store, demand |
| `TransportCostPrepToStore` | center, store, cost per unit |

Capacities are 300, 500 and 800. Demands are 300, 500, 400 and 200.

</details>

---

*Small numbers, but the same question every grocer has: where does it go, and what does it cost to get it there?*
