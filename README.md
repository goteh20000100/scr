# Skydash ☼

A responsive weather dashboard with live current conditions, an hourly forecast, and a 7-day outlook. Search for a city or use your device location, and switch between Celsius and Fahrenheit.

## Run locally

No build step, dependencies, or API key required. Clone the repository and open `index.html` in a modern browser, or serve the folder with any static file server. For example:

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Features

- City search with location names from Open-Meteo's geocoding service
- Current conditions, feels-like temperature, humidity, wind, and precipitation chance
- Scrollable 24-hour forecast and 7-day forecast
- Celsius/Fahrenheit and matching wind-speed units
- Optional browser geolocation (requires permission and a secure context; localhost is supported)
- Responsive layout and accessible status announcements

## Data and privacy

Weather and geocoding data are provided by [Open-Meteo](https://open-meteo.com/). No API key is needed. The dashboard does not store or transmit personal data; choosing “Use my location” sends coordinates to Open-Meteo to retrieve a forecast.

## Files

- `index.html` — dashboard structure
- `styles.css` — responsive visual design
- `app.js` — API requests and forecast rendering
