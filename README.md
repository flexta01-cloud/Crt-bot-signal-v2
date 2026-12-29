# CRT Signal Bot V2

Android-friendly Progressive Web App (PWA). Upload these files to a **new** public GitHub repository, with `index.html`, `manifest.json`, `sw.js`, and `icon.svg` at the repository root. Enable GitHub Pages from `main` / root, then open the Pages URL in Chrome and choose Install.

## Included
- XAUUSD, USTEC as a NAS100 proxy, US500, EURUSD
- H4 directional bias
- H1 three-candle CRT sweep/reclaim interpretation
- M15 displacement and structure-shift checks
- M5 FVG and retracement checks
- 85/100 threshold, diagnostic pass/fail display, near-qualified observations
- In-app alerts only, manual execution only

## Important implementation notes
This is a fresh V2 implementation based on the rule sequence agreed in chat. It is **not a verified copy** of every hidden detail of the former V1 strategy. The Biquote endpoint and response format are inherited from the earlier prototype and must be checked against the live service. If the service uses different parameter names or response fields, the feed adapter in `index.html` will need adjustment.

The current score is a confluence score. A signal additionally requires direction alignment, M15 MSS, an M5 FVG and retracement, and a score of at least 85. Near-qualified setups are observations only.

This prototype is not backtested, does not place trades, does not calculate position size, and does not verify Headway spreads, contract specifications, or execution prices. USTEC is used as a possible proxy for NAS100. Confirm symbols and data on Headway demo before relying on any signal. Scanning runs only while the app is open and active.
