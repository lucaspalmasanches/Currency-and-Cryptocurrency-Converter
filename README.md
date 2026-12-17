# Currency and Cryptocurrency Converter

**Live demo:** https://lucaspalmasanches.github.io/Currency-and-Cryptocurrency-Converter/

A web converter between fiat currencies (BRL, USD, EUR, GBP and JPY) and Bitcoin, using live data from two public APIs. It started as an introductory JavaScript lesson at [DevClub](https://www.devclub.com.br/), which I extended with Bitcoin support, a second API, input validation and a responsive layout.

<p align="center">
  <img src="assets/ConversorMoedaDesktop.png" alt="Converter on desktop" width="40%">
  <img src="assets/ConversorMoedaTablet.png" alt="Converter on tablet" width="28%">
  <img src="assets/ConversorMoedaCelular.png" alt="Converter on mobile" width="18%">
</p>

## How it works

| Data | Source | Notes |
|---|---|---|
| Fiat exchange rates | [ExchangeRate-API open endpoint](https://www.exchangerate-api.com/docs/free) (`open.er-api.com`) | No API key; rates are updated once a day, so they are fetched once per visit. The terms ask for a credit link, shown in the page footer. |
| Bitcoin price (BTC/BRL) | [Binance market data endpoint](https://developers.binance.com/docs/binance-spot-api-docs/faqs/market_data_only) (`data-api.binance.vision`) | No API key; public market data only. |

Every conversion goes through USD: the amount is converted to USD with the fiat rates, then to the target currency. Bitcoin is converted through its BRL price.

### Why there is no API key

An earlier version used the keyed ExchangeRate-API endpoint and tried to read the key from a `.env` file. That cannot work in a static site: code that runs in the browser has no access to environment variables, and any key shipped to the browser can be read by anyone. Since both APIs offer public endpoints, the converter now uses them, and nothing sensitive lives in the code.

## Tech

HTML, CSS and JavaScript (no framework): `fetch` with `async/await`, `Intl.NumberFormat` for currency formatting, and DOM manipulation.

## Running locally

```bash
git clone https://github.com/lucaspalmasanches/Currency-and-Cryptocurrency-Converter.git
cd Currency-and-Cryptocurrency-Converter
```

Open `index.html` in the browser, or serve the folder with any static server (for example, the Live Server extension in VS Code). No setup or keys are needed.

## What I learned

- Consuming two different REST APIs and combining their data in a single conversion
- Asynchronous JavaScript with `fetch`, `async/await` and error handling for failed requests
- Formatting money for different locales with `Intl.NumberFormat`
- Why an API key cannot be protected in front-end code, and how to design around it

## Credits

Fiat rates: [Rates By Exchange Rate API](https://www.exchangerate-api.com). Bitcoin price: [Binance](https://www.binance.com).
