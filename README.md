# AnyLogic Production Adjustment Simulation

A system dynamics simulation model built in **AnyLogic** examining how finished-goods inventory and workforce respond to different demand shocks under adjustment delays.

## Model Overview

- **Stock Variables:** `goodsWarehouse` (initial value: `300`), `laborForce` (initial value: `100`)
- **Key Parameters:**
  - `inventoryNorm`: `300`
  - `timeToAdjustInventory`: `3` (months)
  - `timeToAdjustEmployment`: `5` (months)
  - `productionEfficiency`: `1`
- **Demand Scenarios (`scenario`):**
  - `STEP` (`0`): Jumps from `100` to `150` goods/month at month `20` and remains at `150` through month `100`.
  - `RAMP` (`1`): Rises gradually from `100` to `140` goods/month between months `20` and `60`, then stays at `140`.
  - `PULSE` (`2`): Jumps to `150` goods/month at month `20`, stays there until month `80`, and returns to `100` goods/month at month `80`.

## Repository Contents

- `production-adjustment.alp` — AnyLogic simulation model and `CompareDemandScenarios` experiment.
- `production-adjustment-report.docx` — Scenario comparison plots and Q1–Q4 system dynamics analysis.
