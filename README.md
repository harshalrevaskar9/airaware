# AirAware — Smart Air Quality Monitor & Predictor

**AirAware** is a responsive web application built with **Flask**, **NumPy**, and interactive **HTML5 Canvas/SVG** visualizations to help people **monitor**, **understand**, and **predict** air pollution and its health impacts.

## Features
- **Live Monitor**: Real-time US EPA AQI gauge, 6-pollutant WHO guideline comparison (`PM2.5`, `PM10`, `O3`, `NO2`, `SO2`, `CO`), 24h lung burden equivalent, meteorological dispersion conditions, global city watchlist, and worldwide city search + geolocation.
- **48h Predict & What-If Simulator**: Hourly AQI forecast chart with confidence intervals, optimal 3-hour clean-air outdoor window finder, peak risk alerts, and an interactive atmospheric simulator (adjust Traffic, Industrial Output, Wind Speed, Humidity, and Thermal Inversion).
- **Understand Sources**: Causal source attribution donut and driver breakdown plus an interactive Pollutant Science & Health Guide.
- **Spatial Micro-Zone Map**: Interactive neighborhood sensor network visualization showing wind-plume dispersion across urban zones.
- **Health & Smart Alerts**: Personalized respiratory risk calculator across 5 user profiles, safe outdoor duration & inhaled PM2.5 estimate, mask/indoor advice, and configurable AQI alert thresholds.

## Run Locally
```powershell
cd C:\Users\HARSHAL\.gemini\antigravity\scratch\airaware
python app.py
```
Then open `http://127.0.0.1:5050` in your browser.

## Run Tests
```powershell
cd C:\Users\HARSHAL\.gemini\antigravity\scratch\airaware
python -m unittest discover -s tests -v
```
