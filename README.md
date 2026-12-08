# Supporting Materials for MKMGM

This repository provides supporting data and experimental 
results for the manuscript:

"Prediction-driven scenario optimization for water environmental 
management in the Yangtze River Basin by an enhanced grey 
forecasting–learning framework."

The study covers 26 cities and prefectural-level units in 
the Yangtze River Basin from 2012 to 2024.

## 1. File Description

| File | Description |
|---|---|
| data2026原始.xlsx | Environmental and socioeconomic data covering 21 indicators for the 26 study units. |
| 26个城市前5个主要交互项数据.xlsx | Five preselected interaction features and historical WECC records for each study unit. |
| 6水环境承载力.zip | Supporting materials for WECC assessment. |
| selection.csv | Adaptive interaction-selection results, including forecasting origins, selected features, and validation MAE. |
| predictions.csv | WECC forecasting results for performance evaluation. |

## 2. Data Sources

Data were primarily collected from the China City Statistical 
Yearbook, municipal statistical yearbooks, statistical 
communiqués on national economic and social development, 
water resources bulletins, and ecological and environmental 
reports.

Detailed indicator definitions, units, and source information 
are provided in the accompanying bilingual data-source table.

## 3. Data Preprocessing

Missing observations were supplemented using linear 
interpolation or the GM(1,1) model. Benefit-type and 
cost-type indicators were normalized according to the 
procedures described in the manuscript.
