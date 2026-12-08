# Supporting Materials for MKMGM

## 1. Overview

This repository contains the supporting datasets and 
experimental results for the manuscript entitled:

"Prediction-driven scenario optimization for water 
environmental management in the Yangtze River Basin 
by an enhanced grey forecasting--learning framework"

The empirical study covers 26 cities and prefectural-level 
units in the Yangtze River Basin from 2012 to 2024.

## 2. Description of Supporting Files

### data2026原始.xlsx

Environmental and socioeconomic indicator data for the 
26 study units during the period 2012–2024.

The dataset contains the 21 indicators described in Table 1 
of the manuscript.

### 26个城市前5个主要交互项数据.xlsx

The five preselected interaction features for each of 
the 26 study units, together with the corresponding 
historical WECC records.

These interaction features constitute the candidate inputs 
for the adaptive interaction-selection procedure.

### 6水环境承载力.zip

Supporting materials related to water environmental 
carrying capacity assessment.

### selection.csv

Adaptive interaction-selection results for different 
cities and forecasting origins.

The file records the forecasting origin, number of 
selected interaction features, selected feature identifiers, 
and cross-validation MAE.

### predictions.csv

Forecasting results supporting the empirical analysis.

## 3. Data Sources

The environmental and socioeconomic data were primarily 
collected from Chinese statistical yearbooks, official 
statistical communiques, water resources bulletins, 
and ecological and environmental reports.

Detailed bilingual information on the indicators and 
their corresponding data sources is provided in the 
accompanying data-source table.

## 4. Data Preprocessing

Missing observations within individual time series 
were supplemented using linear interpolation.

Missing observations at the endpoints or over extended 
consecutive periods were estimated using GM(1,1).

Benefit-type and cost-type indicators were processed 
according to the normalization procedures described 
in the manuscript.

## 5. Correspondence with the Manuscript

Section 3.2:
Water environmental carrying capacity assessment.

Section 3.3:
Interaction selection and MKMGM forecasting.

Section 4.1:
Study area, indicator definitions, and data preparation.

Section 4.2:
Comparative forecasting experiments.

Section 4.3:
Ablation and sensitivity analysis.

Sections 4.4 and 4.5:
Future WECC projections and management scenario analysis.
