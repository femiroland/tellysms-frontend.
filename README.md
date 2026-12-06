# TellySMS Front End

A fintech-style web app for buying virtual phone numbers to receive SMS verification codes, topping up airtime and data, and managing a Naira wallet. Built with plain HTML, CSS and JavaScript, no framework and no build step.

**Live demo:** add your Vercel URL here after deploying.

## Features
- Public landing page (hero, how it works, countries, pricing, FAQ)
- Sign up and sign in, transaction PIN confirmation on purchases
- Dashboard with balance card, NGN/USD display toggle and hide-balance control
- Buy numbers by country and service, live code delivery, cancel before SMS
- Airtime and data top-up
- Wallet funding with gateway options, virtual account card and bank transfer
- History with filters and CSV export
- Profile with dark mode, PIN change and two-factor entry point
- Admin portal: gateways, virtual-account gateway, number and utility providers with priority, data plans, prices
- Terms, Privacy and No-Refund pages
- Mobile-first layout, dark and light themes, inline SVG icons

## Demo mode
With no backend configured the app runs entirely in the browser and saves to `localStorage`. Payments, SMS codes and provider calls are simulated.
- Demo admin: `admin@tellysms.com` / `admin123` (PIN `1234`)
- Or create your own account on the sign-up page

## Structure
```
index.html           markup shell and meta tags
config.js            optional backend URL (window.TELLY_API)
assets/css/styles.css
assets/js/app.js     router, views and state
assets/favicon.svg
docs/API.md          the backend contract the UI expects
vercel.json          headers and clean URLs
```

## Run locally
```
npx serve .
```
or open `index.html` in a browser.

## Deploy to Vercel
1. Push this repo to GitHub (below).
2. In Vercel choose **Add New > Project**, import the repo.
3. Framework preset: **Other**. Leave build command and output directory empty. Deploy.

Routing uses the URL hash (`#dash`, `#wallet`), so no rewrites are needed.

## Push to GitHub
```
git init
git add .
git commit -m "TellySMS front end"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/tellysms-frontend.git
git push -u origin main
```

## Connect a backend
Uncomment `window.TELLY_API` in `config.js` and implement the endpoints in [docs/API.md](docs/API.md). The UI then stops simulating and talks to your API.

## Author
Built by **Femi Roland**, front-end developer.
- X: [@thefemiroland](https://x.com/thefemiroland)
- LinkedIn: [linkedin.com/in/femiroland](https://www.linkedin.com/in/femiroland)

Licensed under MIT.
