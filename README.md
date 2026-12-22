# ShopManager BD

Multi-tenant E-commerce SaaS Management Platform built with **React + Vite + Tailwind CSS**, **Node.js + Express**, and **Firebase (Auth & Firestore)**.

## Local Development

```bash
npm install
npm run dev
```

Copy `.env.example` to `.env` and fill in your environment variables if you want live AI, courier, or payment integrations. Do **not** commit `.env` to GitHub.

## Production Build & Start (Local)

```bash
npm run build
npm start
```

The Express server (`server.js`) automatically reads `process.env.PORT` (default `3000`), serves the compiled frontend from `dist/`, handles React Router SPA fallbacks, and keeps `/api/*` routes strictly separated (unknown `/api/*` paths return JSON `404`).

## Deploy to Render (Single Web Service)

1. Push this repository to **GitHub**.
2. Go to [Render](https://render.com) → **New +** → **Web Service** and connect your GitHub repository (or use **Blueprint** to auto-read `render.yaml`).
3. Configure the Web Service settings:
   - **Runtime**: `Node`
   - **Build Command**: `npm install --include=dev && npm run build`
   - **Start Command**: `npm start`
   - **Health Check Path**: `/api/health`
4. Add Environment Variables in Render (**Environment** tab):
   - `NODE_ENV` = `production`
   - `APP_URL` = `https://<your-service>.onrender.com`
   - `GEMINI_API_KEY` = *(optional — enables Alo AI, Order Parsing, Reply Suggestions)*
   - `STEADFAST_API_KEY`, `STEADFAST_SECRET_KEY`, `PATHAO_CLIENT_ID`, `PATHAO_CLIENT_SECRET`, `REDX_API_TOKEN` = *(optional — live courier booking; otherwise Demo Mode)*
   - `BKASH_APP_KEY`, `SSLCOMMERZ_STORE_ID` = *(optional — live payment gateways; otherwise Sandbox/Demo Mode)*
5. **Firebase Authorized Domain (গুরুত্বপূর্ণ):**
   After Render gives you your live URL (`https://<your-service>.onrender.com`), open **Firebase Console → Authentication → Settings → Authorized domains** and add `<your-service>.onrender.com` so Google Sign-In works on your live Render site.
