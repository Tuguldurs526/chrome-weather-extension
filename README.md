<div align="center">

# Tugo Weather

**The forecast, without the clutter.**

A clean Chrome extension for checking current weather and upcoming forecasts, built with React and TypeScript.

[Install from Chrome Web Store](https://chromewebstore.google.com/detail/kelfigfhomnnebheemdoobjedlcbohfa) · [Source code](https://github.com/Tuguldurs526/chrome-weather-extension) · [Issues](https://github.com/Tuguldurs526/chrome-weather-extension/issues)

</div>

---

![Weather extension interface](image.png)

## What it does

- Search for weather in cities around the world.
- See current conditions, humidity, and wind.
- Review a five-day forecast.
- Switch between Celsius and Fahrenheit.
- Save the API key and preferences locally in the browser.

## Technology

**React · TypeScript · Vite · Tailwind CSS · Chrome Manifest V3 · OpenWeather API**

## Getting started

### Install

Install from the [Chrome Web Store](https://chromewebstore.google.com/detail/kelfigfhomnnebheemdoobjedlcbohfa), then enter your own OpenWeather API key in the extension's Options page.

### Local development

```bash
git clone https://github.com/Tuguldurs526/chrome-weather-extension.git
cd chrome-weather-extension
npm install
npm run dev
```

To build the extension:

```bash
npm run build
```

Open `chrome://extensions`, enable **Developer mode**, select **Load unpacked**, and choose the generated `dist/` folder.

## Configuration and privacy

Create an API key at [OpenWeather](https://openweathermap.org/api). The extension makes weather requests using the key you provide and stores it with your local browser preferences.

The project does not include analytics or an account-based tracking service. Your browser communicates with the weather provider to retrieve forecast data; review that provider's privacy practices before using its API.

**Do not commit personal API keys or include them in screenshots.**

## Development

```bash
npm run lint
npm run build
```

Found an issue or have a feature request? [Open an issue](https://github.com/Tuguldurs526/chrome-weather-extension/issues).

## License

[MIT](LICENSE).
