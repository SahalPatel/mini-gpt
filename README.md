This repository contains a notebook (fastag.ipynb) that performs exploratory data analysis (EDA), geospatial mapping, and statistical checks on FASTag-style toll transaction logs. The notebook includes data cleaning, VIF (multicollinearity) checks, time/distance/speed feature extraction, interactive maps (Folium / GeoPandas), and visualizations (Matplotlib / Plotly).
Loads FASTag-style transaction logs (timestamped toll records).
Cleans and standardizes columns (timestamps, coords, numeric fields).
Adds derived features:
Time difference between consecutive transactions per tag
Haversine distance between toll booths
Estimated speed (km/h) between tolls
Rolling counts / rate features
Data quality checks and EDA (missing values, distributions).
Multicollinearity check (VIF) and basic statistical tests.
Interactive geospatial visualizations using Folium and GeoPandas:
Map of toll booths / transactions
Route visualizations for individual FASTag IDs
Plots with Matplotlib, Seaborn, and Plotly for exploration.
Requirements : Primary Python libraries used in the notebook:
pandas, numpy
matplotlib, seaborn, plotly
statsmodels (VIF & statistical checks)
folium, geopandas, shapely (geospatial)
scikit-learn (preprocessing / encoding)
