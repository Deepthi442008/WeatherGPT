# WeatherGPT
WeatherGPT is a browser-based weather assistant prototype with location-based forecasts, map layers, climate history, activity advisories, multilingual UI, and accessibility controls.

About WeatherGPT

WeatherGPT is a responsive, browser-based weather assistant prototype. It brings location search, weather forecasts, map views, historical charts, activity guidance and a conversational interface together in one website. The project focuses on making weather information easier to find and understand on desktop and mobile screens.

### Features

- Search for a city and use the selected location across the website.
- View current conditions, hourly forecasts and a seven-day outlook.
- Switch between Celsius and Fahrenheit and inspect temperature charts.
- Explore a Leaflet street map with selectable temperature, rainfall, wind, cloud and warning layers.
- Review a twelve-month climate chart and select a year and measure in the historical explorer.
- Choose an activity sector and task to view suggested plans and step-by-step guidance.
- Use a weather chat interface with suggested questions.
- Adjust language, notifications, voice, text-size and contrast settings.

### Technology and data

The front end uses HTML, CSS and JavaScript. When online, it can request location and weather information from Open-Meteo services and display street-map tiles through Leaflet and OpenStreetMap. Historical natural-event lookups use NASA EONET where available. Voice input and spoken responses depend on browser support, device settings and microphone permission.

### Scope and limitations

This is a front-end prototype, not an operational forecasting or warning service. Its chat uses client-side example responses and is not connected to a deployed AI language model. The weather-map overlays are illustrative, not live meteorological layers. The prototype does not integrate operational GFS/WRF model feeds or distribute official government warnings. Data availability depends on external services and network access; users should check current official advisories before making safety-critical decisions.

The interface text is currently translated into English, Hindi, Bengali, Tamil, Telugu and Marathi. Other listed language options may depend on speech support and do not necessarily have translated interface text.
