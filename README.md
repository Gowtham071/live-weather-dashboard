# Live Weather Dashboard with Fetch API

A responsive weather web application that fetches real-time city temperatures, WMO weather conditions, and 5-day forecasts using the **Open-Meteo Geocoding & Forecast APIs** for the **InternCircle Internship** project.

## Features Implemented
- **City Geocoding (`findCity`):** Queries Open-Meteo's geocoding endpoint to resolve city names to latitude and longitude, throwing a clear error when no matching city exists.
- **Real-Time & 5-Day Weather (`getWeather`):** Fetches current temperature, weather codes, and 5-day daily high/low temperatures.
- **WMO Weather Code Mapping:** Maps numeric WMO codes into descriptive text, crisp SVG icons, and emoji-free category labels (`Clear`, `Cloudy`, `Rain`, `Drizzle`, `Fog`, `Snow`, `Storm`).
- **Safe DOM Rendering:** Builds current and 5-day forecast cards dynamically with `document.createElement` and `textContent`, formatting dates via `toLocaleDateString`.
- **Complete State & Error Handling:** Displays loading status while disabling the search button, handles empty inputs, reports `City not found`, and catches network failures cleanly.
- **Persistent Last City:** Saves the last searched city in `localStorage` so the dashboard reloads automatically on return visits.

## Project Structure
```text
live-weather-dashboard/
├── index.html   # Search form, status region, current weather & 5-day forecast containers
├── style.css    # Responsive dark-themed dashboard & 5-column forecast grid
├── app.js       # Async Fetch API calls, WMO code map, state handling & localStorage
└── README.md    # Project documentation
```
