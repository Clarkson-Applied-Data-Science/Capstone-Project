# Indoor Air Quality Prediction
## Meenakshy Manju

### 1. Overview

This project predicts indoor fine particle concentration (PN03) in a university classroom using indoor and outdoor air quality data and HVAC operational variables. Two Random Forest models are trained on different baseline periods and applied to weekday occupied daytime hours (6 AM – 6 PM). Data collected from September to November 2025 in CAMP 176 at Clarkson University were taken for the analysis.

### 2. Data Sources

#### Indoor Sensors — CAMP 176 Classroom
| Sensor ID | Position|
| ------------- | ----------|
| 4241 | Front of room|
| 43007 | Left of room|
| 43008 | Right of room|
| 43009 | Back of room|

Variables collected: `pn03`,`pn05`,`pn10`,`pn100`,`pn50`,`pn25`, `temp_htu`, `temp_scd`, `hum_htu`, `hum_scd`, `tvoc`. Readings from all four sensors are averaged per timestamp to produce a single indoor measurement per variable.

#### Outdoor Sensors — Rooftop
Two rooftop sensors: 49013 and 49014 <br>
Variables collected: outdoor temperature, humidity, TVOC and particle counts PN05, PN10, PN25, PN100.
Readings from two sensors are averaged per timestamp to produce a single outdoor measurement per variable.

#### HVAC Data
Extracted from raw CSV files (CB-277-AHU-015-MA_*.CSV) logged at 15-minute intervals. Two control variables are extracted:

| Variable | Point System Name | Description |
| ------------- | ----------|------------- |
| MAD | CB-277-AHU-015.MAD | Mixed Air Damper position (0 = recirculation, 100 = full outdoor air) |
| VFD | CB-277-AHU-015.RAF.VFD | Variable Frequency Drive — supply fan speed |

### 3. Data Preprocessing

All three data sources are merged on a shared `unix` timestamp column into one structured table.

Key steps:
- Convert unix timestamps to datetime format
- Average indoor sensor readings across all four sensors per timestamp
- Parse HVAC CSV files by filtering on point system name and 15-minute trend interval
- Extract engineered features: `hour`, `date`, `day_type` (weekday/weekend), `is_break`
- Apply log transformations to skewed particle and environmental variables

### 4. Results and Model Building

| Notebook | Training Data | Filter Condition |
| -------------------------------- | ---------------------------- | -------------------------------------------- |
| `Night_model_building.ipynb` | Nighttime hours | `hour >= 18` or `hour < 6` |
| `Weekend_model_building.ipynb` | Weekends + break days | `day_type == 'weekend'` or `is_break == 1`, `6 AM – 6 PM` |

#### A. Night_model_building.ipynb 

**Predicted vs Actual PN03** <br>
![Scatter plot](images/scatterplot_night.png) <br>
The scatter plot shows that the nighttime model follows the diagonal reference line reasonably well at lower PN03 values but begins to overpredict at higher concentrations (above 1000). This suggests the model captures general outdoor-driven particle behavior at night but struggles with extreme values. <br>

**Random Forest Feature Importance** <br>
![Night model feature importance](images/feature_importance_night.png) <br>
Outdoor humidity (`hum_htu_out`) is by far the strongest predictor in the nighttime model, with an importance score of approximately 0.72. Outdoor PN25 and PN03 follow at a much lower level (~0.2 and ~0.05). MAD and VFD contribute almost nothing, which is expected — MAD is fixed at 0 after mid-October and VFD is constant throughout. The dominance of outdoor humidity is likely a proxy for outdoor temperature, since both variables shift together across the September–November seasonal transition. <br>

**Predicted vs Actual PN03 — Full Time Series** <br>
![Time series plot of actual and predicted pm03 values](images/actual&predicted_night.png) <br>
The time series plot shows that predicted and actual PN03 track each other closely during September and early October when outdoor air conditions are the dominant driver. After mid-October, when MAD switches to 0 and the building enters full recirculation mode, both actual and predicted values drop sharply and activity becomes sparse. The model captures the overall seasonal trend but misses several sharp spikes in the actual values, particularly in mid-September.<br>

**Mean Prediction Error by Hour** <br>
![Residual plot](images/residual_night.png) <br>
The hourly error plot (Actual − Predicted) shows that the nighttime model underpredicts slightly in the early morning hours (6–7 AM), stays near zero around 9 AM – 12 PM, and then increasingly underpredicts from 1 PM onward, reaching a peak error of around +28 at 2–3 PM. This pattern suggests the model underestimates afternoon PN03 levels, likely because afternoon occupancy activity drives particle concentrations higher than what the nighttime training data can represent.

#### B. Weekend_model_building.ipynb

**Predicted vs Actual PN03** <br>
![Scatter plot](images/scatterplot_weekend.png) <br>
The weekend model scatter plot shows a similar pattern to the nighttime model but with a notable cluster of points where predicted values are capped around 1500–1750 while actual values extend higher. This suggests the model was not exposed to extreme PN03 events during weekend/break training periods and therefore cannot predict the high spikes that occur during occupied weekday hours. <br>

**Random Forest Feature Importance** <br>
![Feature importance](images/feature_importance_weekend.png) <br>
MAD is the strongest predictor in the weekend model with an importance score of approximately 0.78. This makes physical sense, weekend and break-day data spans both MAD=100 (September–early October) and MAD=0 (late October–November) periods, so the model learned that whether the damper is open or closed is the single most important factor determining indoor PN03 levels. Outdoor particle counts (pn05_out, pn25_out) and indoor temperature contribute modestly. <br>

**Predicted vs Actual PN03 — Full Time Series** <br>
![Time series plot of actual and predicted pm03 values](images/actual&predicted_weekend.png) <br>
The weekend model time series follows actual values closely in September and early October when MAD is open and outdoor air drives indoor particle levels. After mid-October the pattern flattens in line with the nighttime model, reflecting the MAD=0 recirculation regime. Overall tracking is slightly tighter than the nighttime model during the active period, consistent with MAD being a stronger and more informative feature in this model. <br>

**Mean Prediction Error by Hour** <br>
![Residual plot](images/residual_weekend.png) <br>
The weekend model shows a much larger and more systematic error pattern than the nighttime model. The model overpredicts heavily from 6–8 AM (error around −48 to −50), meaning predicted values are significantly higher than actual values before occupancy begins. The error gradually recovers toward zero by mid-morning and crosses into  underprediction around 2 PM, peaking near +5. This early-morning overprediction is the clearest evidence that the model is applying outdoor-air-driven logic to a time window when the building is empty and recirculating, producing inflated predictions that do not match the actual low-activity conditions.

### 5. Challenges

#### HVAC Variable Limitations
VFD remained constant at 100% throughout the analysis period and was therefore dropped from the model. MAD was fixed at 0 from mid-October through November it was unclear from the data alone whether this was intentional seasonal operation or a mechanical fault, which required direct follow-up with the team.