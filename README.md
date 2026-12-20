# NovaTrade — demo prototype

This repository contains the mobile-friendly NovaTrade demo trading interface.

## Run locally

Open `index.html` in a modern browser. No build step is required.

## Included

- Demo account screen (prototype-only local browser storage)
- Simulated $10,000 starting balance
- Sample Gold, EUR/USD, GBP/USD and BTC/USD market values
- Simulated buy/sell workflow and open positions

## Important limitations

This is a front-end demo only. Market values are illustrative and are not live quotes. Account credentials are stored in browser local storage and are not protected by a production authentication service. Do not enter a real password or personal financial information. Demo trades do not reach a broker and do not use real money.

## Deploy as a static demo with GitHub Pages

1. Create or open the GitHub repository for NovaTrade.
2. Upload `index.html` and this `README.md` to the repository root.
3. Commit the files to the default branch.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select the default branch and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site, then open the URL shown in the Pages section.

## Before any real-money functionality

Do not enable real deposits, withdrawals or trading from this static prototype. A production service needs a properly authorised South African regulatory and broker arrangement, secure server-side authentication, a broker API integration, KYC/AML controls, payment and withdrawal partners, audit logging, privacy/security controls, risk disclosures and independent testing. No live brokerage connection is included here.
