# Imali

A React Native (Expo) app for looking up stocks, forex and cryptocurrencies and charting them with technical indicators. I built it in 2021 as my senior Independent Study thesis in computer science at The College of Wooster, advised by Heather Guarnera. Thesis title: *Imali: A Technical Analysis Mobile Application in React Native*.

**Status: archived.** This is a 2021 student project kept as a record. It targets Expo SDK 40 and won't run on current Expo tooling without an upgrade.

## What it does

- Searches for a stock by name or ticker, and shows its company overview and daily price history from the Alpha Vantage API.
- Draws candlestick and line charts with Victory Native, with an exponential moving average and RSI.
- Shows company logos from Clearbit's Name to Domain API, which Clearbit retired for free accounts in 2025, so logos no longer load.
- Includes an onboarding flow and a Resources tab. The Forex and Crypto tabs reuse the stock screen and were not finished.

## Running it

1. `yarn install`
2. Copy `.env.example` to `.env` and add an Alpha Vantage key.
3. `yarn start`

`react-native-dotenv` is installed but was never added to `babel.config.js`, so as committed the app's `process.env` values are empty at runtime.
