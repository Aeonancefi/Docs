# Household Demand Intelligence

## Original request
Record the researched household consumption and spending forecasting concept as an actionable task, including its problem, proposed direction, and implementation subtasks.

**Severity:** Additive

## Problem
The tracker records spending and item allocations but does not model household stock or consumption. Purchase history alone cannot reliably predict when an item will run out: buying eight packs of tablets every six months records purchased quantity, not actual consumption, and an old dishwasher-tablet purchase may still represent remaining stock.

## Task
Design a Household Demand Intelligence capability that forecasts household consumption, replenishment, and future spending at item, subitem, category, and household levels where the evidence supports it.

## Suggested solution
Treat the household as a small demand-planning system, but start with transparent statistical baselines rather than neural networks. Maintain product/package identity, base measurement units, optional stock observations, and stock-change events. Derive consumption from completed stock/run-out cycles and observations; mark uncertain or incomplete periods rather than inventing consumption. Produce two related forecasts:
1. **Consumption and replenishment:** expected units or quantity consumed, estimated stock, and likely restock window.
2. **Financial forecast:** normalized monthly cost and expected cash outflow by likely purchase period.

Forecast eligibility depends on item behavior. Tablets, detergent, and cooking oil may support quantity-per-day estimates; irregular potatoes, pasta, and mixed purchases may only support broad category spending trends. Do not force every item into a consumption model.

## Context and constraints
- Product identity must support package quantity and nested contents, e.g. one pack contains several bags and each bag contains a known tablet count.
- Base units include count/tablets, ml, litres, grams, and kilograms, with explicit conversions.
- Track purchases, consumption, waste, stock corrections, and optional transfers between storage locations.
- Do not infer that a purchase was fully consumed merely because a long time elapsed.
- Restocking before previous stock is exhausted must not falsely mark previous stock as consumed.
- Support horizons: 30 days, 90 days, 6 months, 12 months, and 24 months.
- Keep normalized cost separate from cash-flow timing. For example, 1,200 UAH every six months is 200 UAH/month normalized cost but a likely 1,200 UAH purchase-period outflow.
- Preserve source amounts/currencies and apply the project's explicit FX policy.
- Product research is directional, not proof of market completeness:
  - [Pantry Rhythm](https://github.com/Sam-ds/pantry-rhythm) tracks purchases and actual run-out dates, estimates consumption from completed cycles, and emphasizes local-first storage.
  - [Pantry Days](https://apps.apple.com/am/app/pantry-days-food-stock/id6755684643) describes daily-use and days-until-run-out estimates from consumption history.
  - [Churchill Systems Demand Forecaster](https://churchillsys.com/churchill-software/replenishment-demand-forecaster/) describes retail product forecasting, seasonality, slow-moving products, and replenishment.
  - [Dataiku retail demand forecasting](https://knowledge.dataiku.com/latest/solutions/retail/solution-demand-forecast.html) describes statistical/deep-learning approaches and backtesting.
- Research did not establish one existing household product combining a canonical bank-connected finance ledger, item-level consumption, and multi-period financial forecasting. This is a bounded search result, not a definitive market census.
- Advanced ML is not an MVP requirement. Use neural networks only if later data volume and backtesting justify them.

## Acceptance criteria
- [ ] Product and package identities represent nested quantities and base units without ambiguous conversions.
- [ ] Purchase, consumption, waste, stock-correction, and stock-observation events are distinguishable.
- [ ] Consumption estimates account for incomplete cycles, remaining stock, and uncertain observations.
- [ ] Forecasts expose horizon, method, confidence/uncertainty, and data sufficiency.
- [ ] Item/category/household forecasts are produced only where behavior and data support them.
- [ ] Normalized spending and expected purchase-period cash outflow are separate outputs.
- [ ] Forecast accuracy is backtested against held-out historical periods and compared with simple baselines.
- [ ] Forecast outputs integrate with category budgets and summaries without changing ledger truth.

## Subtasks
- [ ] Define product identity | Model canonical item, brand/variant, aliases, and category.
- [ ] Define package composition | Support package, inner pack, and contained-item quantities.
- [ ] Define measurement units | Add count, mass, volume, precision, and safe conversion rules.
- [ ] Define stock event model | Record purchase, consumption, waste, correction, and observation.
- [ ] Define uncertainty and censoring | Avoid treating unknown remaining stock as confirmed consumption.
- [ ] Define consumption estimators | Start with completed cycles, rolling rates, and exponential smoothing.
- [ ] Define intermittent demand handling | Evaluate Croston-family methods only for sparse patterns.
- [ ] Define forecast hierarchy | Use item/subitem forecasts where meaningful and category fallback where coherent.
- [ ] Define financial forecast outputs | Separate normalized monthly cost from expected cash outflow timing.
- [ ] Define seasonality handling | Require repeated cycles before seasonal adjustments.
- [ ] Define horizons and confidence | Cover 30-day through 24-month outputs with uncertainty ranges.
- [ ] Define model evaluation | Backtest, compare baselines, track error, and reject unhelpful complexity.
- [ ] Integrate budgets and reports | Expose forecasts without mutating actual transactions or balances.
- [ ] Add representative test cases | Include tablets, oil, detergent, irregular groceries, and long-held stock.

## Pull-request allocation
One focused design/specification PR for data model, forecast semantics, evaluation strategy, and staged roadmap. Runtime implementation should be split into later PRs by owning repository.

## Verification
Not started. Product research and algorithm recommendations are starting points, not final technology decisions.
