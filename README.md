# SkyCast
A lightweight seven-day weather dashboard using Open-Meteo forecast and geocoding APIs.

## Run locally
Open index.html in a modern browser with internet access. Alternatively run `python -m http.server 8000` in this folder and visit http://localhost:8000.

## Features
City search, current temperature, humidity and wind, seven-day forecast, threshold-based planning advice, responsive layout and error handling.

## Architecture
Browser UI → Open-Meteo geocoding → latitude/longitude → forecast API → dashboard. No backend, database, API key or custom ML model is required.

## Tests
With Node.js installed, run `node test.js`. These checks cover weather labels and advice rules. Live API and browser behavior should be manually tested before submission.

## Deploy
Upload the files to a GitHub repository, then Settings → Pages → Deploy from a branch → main / root.

## Limitations
Internet required. Search selects the first matching city. Advice uses simple illustrative thresholds, not official emergency alerts. Forecast accuracy depends on the provider. Data attribution: https://open-meteo.com/ . Check provider terms before commercial use.
