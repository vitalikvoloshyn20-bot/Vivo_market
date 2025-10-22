# ViVo market - Demo E-commerce (Vite + React)

This is a demo e-commerce project (storefront + simple server) preconfigured with:
- React + Vite frontend
- TailwindCSS
- i18n (English + Portuguese)
- Simple Express server with Stripe checkout integration (server stub)
- Product catalog in `src/data/products.json`
- Logo (SVG) and sample images (placeholders)

## Quick start (frontend)
1. Install dependencies:
```bash
npm install
```
2. Run frontend:
```bash
npm run dev
```
Open `http://localhost:5173`.

## Server (payments)
Run the server (for Stripe checkout/session):
```bash
node server/index.js
```
Set environment variables (copy `.env.example` to `.env` and add keys).

## Notes
- This is a demo scaffold. For production: configure HTTPS, proper webhook handling, email sending (SendGrid), and store orders in a real DB.
- To deploy: Vercel for frontend + Render/Heroku for server or use a single hosting that supports both.

Enjoy — ViVo market!
