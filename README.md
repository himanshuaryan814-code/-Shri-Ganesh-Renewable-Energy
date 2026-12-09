# Shri Ganesh Renewable Energy — GitHub-ready website

A responsive React + TypeScript + Vite website starter for Shri Ganesh Renewable Energy.

## Run locally
1. Install Node.js 20 or newer.
2. Extract this folder and open it in VS Code.
3. Run `npm install`
4. Run `npm run dev`
5. Open the local URL shown in the terminal.

## Build
Run `npm run build`. Vite outputs the production site to `dist/`.

## Deploy to Vercel
1. Push this folder to a GitHub repository.
2. In Vercel, import that repository.
3. Framework preset: **Vite**.
4. Build command: `npm run build`
5. Output directory: `dist`
6. Deploy.

## Important before publishing
- Quote forms validate the customer's name, Indian mobile number and requested solar capacity, then open a prefilled WhatsApp message. The website does not store or send customer details to any other service.
- Configure the WhatsApp destination in `src/App.tsx` by changing `WHATSAPP_NUMBER` to the owner's number in international format using digits only (no `+` or spaces). The current value reuses the number already present in the site's WhatsApp link.
- Solar savings are indicative estimates, not guaranteed outcomes.
- The supplied certification/approval labels are shown as **items to verify**, not claims that the business holds those credentials. Confirm evidence before changing them to verified.
- Gallery cards use stock/demo imagery and are labelled as illustrative, not as verified completed company projects.
- Replace the image URLs with authorized company installation photos where available.
- The supplied business figures, reviews, rating and address should be confirmed by the owner before public launch.

## Project structure
- `src/App.tsx` — site content and interactive behaviour
- `src/styles.css` — responsive styling
- `src/main.tsx` — React entry point

## Editing business details
Update the `business` object near the top of `src/App.tsx`. Keep contact fields empty until verified.
