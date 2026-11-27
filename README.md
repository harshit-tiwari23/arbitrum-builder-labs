# ArbiLearn — Web3 & Arbitrum Explorer

A 4-page educational website built for Arbitrum Builder Labs (LamprosDAO).

## Live Demo

The deployed project is available at:

**https://harshit-tiwari23.github.io/arbitrum-builder-labs/**

## Pages

- **Home** — Landing page with Arbitrum/Layer 2 overview
- **Concepts** — Visual comparison cards (Web2 vs Web3, ETH vs BTC, and more)
- **Live Prices** — Real-time crypto prices via the CoinGecko API
- **Block Simulator** — Interactive proof-of-work mining simulator

## Features

- Interactive explanations of Web3 and Arbitrum concepts
- Live cryptocurrency prices with 24-hour change indicators
- Browser-based SHA-256 block mining simulation
- Responsive design for mobile, tablet, and desktop
- Built with vanilla HTML, CSS, and JavaScript

## Run Locally

No build step or installation is required.

1. Clone the repository:
   ```bash
   git clone https://github.com/harshit-tiwari23/arbitrum-builder-labs.git
   ```
2. Open `index.html` directly in a browser, or serve the directory with a local static server:
   ```bash
   python3 -m http.server 8000
   ```
3. Visit `http://localhost:8000`.

## Deployment

This project is deployed with GitHub Pages from the `main` branch.

## Known Issues / Future Improvements

- Live Prices may need a backend proxy for CORS in some environments
- Add more coins and historical chart data
