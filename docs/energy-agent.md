# Energy Agent

The STM32 learns demand for the chiller and hot-water tank independently. Each completed five-minute bucket is labeled from dispense activity in the following six buckets. The model uses a bias, sine and cosine of the time of day, and seven weekday indicators. It updates ten logistic regression weights per resource using stochastic gradient descent with L2 regularization.

## From demand to temperature targets

The model estimates whether a dispense will occur in the next 30 minutes. The policy starts with a high threshold of 0.60 and a low threshold of 0.20. The agent adjusts both thresholds based on its business-hours window and derives a deep-idle threshold from the adjusted low threshold.

| Predicted demand | Intent | Chiller preset | Hot-tank preset |
| --- | --- | --- | --- |
| At or above the high threshold | `PEAK_PREP` | Coldest | Hottest |
| Above the low threshold and below the high threshold | `NORMAL` | Default | Default |
| Above the deep-idle threshold and at or below the low threshold | `ECO_IDLE` | Less Cold | Less Hot |
| At or below the deep-idle threshold | `DEEP_IDLE` | Cold Saving | Hot Saving |

Each resource selects its own preset. The reported `intent` summarizes the two resource intents. When the agent is disabled, the policy's normal targets apply and training continues. Weights and learning parameters are saved in reserved flash, with EEPROM as a fallback for writes when configured.

## Inspect the model

In `monitor.py`, use **30** to read the policy and **31** to toggle it. Options **32–35** show or plot the hourly chiller and hot-water forecasts for the next 24 hours. The monitor derives its forecasts from controller telemetry, including the two sets of weights. In the `energy` payload, `p_next30m` is the chiller probability and `p_hot_next30m` is the hot-water probability.

## Proposed Shadow Mode validation

Use an external meter to measure the active policy's energy consumption. Replay or simulate the alternate policy against comparable conditions to estimate its consumption and report the uncertainty separately. Track water temperatures and service readiness alongside energy use so the comparison accounts for the quality of service.

Firmware reference: [EnergyAgent.cpp](../src/EnergyAgent.cpp).
