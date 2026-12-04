# CityWallet

A city wallet app where customers discover nearby merchant offers, save them and redeem them with QR codes, while merchants publish offers, scan redemptions and manage their subscriptions. An AI agent finds real, current deals around you based on time, weather and your interests.

## Features

**For customers**
- **AI-ranked nearby offers:** pick a spot on the map and get deals ranked for the current time, weather, day and your interests, budget and favourite brands
- **Explore by search:** type what you want ("happy hour", "coffee") and get matching deals nearby
- **Save and redeem:** saving an offer creates a QR code valid for 24 hours; the merchant scans it to redeem (one redemption per offer per day)
- **Community offers:** snap a photo of a deal you see in a shop window; AI reads the offer from the image and shares it with other users
- **Customer Pro** subscription through Stripe Checkout, with plan status and invoices in the app

**For merchants**
- **Offer management:** create, pause or reactivate, and delete offers shown to nearby customers
- **QR redemption:** scan a customer's QR code with the phone camera to validate and redeem it
- **Dashboard:** total offers, active offers and redemption counts
- **Merchant Pro** subscription through Stripe Checkout, with plan status and invoices in the app

## How the AI works

```mermaid
flowchart LR
    U[User location, time,<br/>weather, interests] --> API[/api/offers]
    API --> C{Redis cache<br/>30 min, per map area}
    C -- hit --> R[Ranked offers]
    C -- miss --> GP[Google Places]
    C -- miss --> Y[Yelp]
    C -- miss --> T[Tavily web search<br/>for current deals]
    GP --> AG[Groq: Llama 3.3 70B<br/>offer agent]
    Y --> AG
    T --> AG
    AG --> R
```

The agent (`api/_lib/agent.js`) reads venue data, reviews and web results, keeps **only offers with a specific price, discount or promotion** (it is told to skip venues without a real deal rather than invent one), copies merchant names and addresses exactly, and explains why each offer fits right now. A second model (**Llama 4 Scout** on Groq) reads offers from photos for community uploads.

## Architecture

```mermaid
flowchart LR
    B[React app<br/>Vite, React Query, Zustand] --> S[Express server / serverless functions<br/>16 API routes]
    B --> SA[Supabase Auth]
    B --> GM[Google Maps]
    S --> DB[(Supabase Postgres)]
    S --> RC[(Upstash Redis cache)]
    S --> GQ[Groq LLMs]
    S --> GP[Google Places]
    S --> YL[Yelp]
    S --> TV[Tavily]
    S --> W[Open-Meteo weather]
    S --> ST[Stripe<br/>checkout, subscriptions, invoices]
```

The same `api/` handlers run as serverless functions on Netlify or Vercel, or behind the Express server in `server.js` (Railway and local development).

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, React Router, React Query, Zustand, Tailwind CSS, Google Maps (`@vis.gl/react-google-maps`) |
| QR | `qrcode` / `react-qr-code` to generate, `jsQR` to scan with the camera |
| Backend | Node.js, Express 5, serverless functions (Netlify / Vercel) |
| Data | Supabase (Postgres + Auth), Upstash Redis |
| AI and data APIs | Groq (Llama 3.3 70B, Llama 4 Scout), Google Places, Yelp Fusion, Tavily, Open-Meteo |
| Payments | Stripe Checkout and Billing |

## API

| Route | Method | Purpose |
|---|---|---|
| `/api/offers` | POST | AI-ranked offers near a location |
| `/api/explore` | POST | AI offers for a search query |
| `/api/weather` | GET | Current weather for the context strip |
| `/api/save-offer` | POST | Save an offer and issue a 24-hour QR code |
| `/api/saved-offers` | GET | A user's saved offers |
| `/api/validate-qr` | POST | Merchant checks a QR code |
| `/api/redeem-qr` | POST | Merchant redeems a QR code |
| `/api/merchant-offers` | GET, POST, PATCH, DELETE | List, create, pause/reactivate and delete merchant offers |
| `/api/nearby-merchant-offers` | GET | Merchant offers near the user |
| `/api/upload-community-offer` | POST | Read an offer from a photo and share it |
| `/api/community-offers` | GET | Community-shared offers |
| `/api/get-profile`, `/api/save-profile` | GET, POST | User preferences |
| `/api/create-checkout` | POST | Start a Stripe subscription checkout |
| `/api/subscription-status` | GET | Current plan |
| `/api/invoices` | GET | Stripe invoices |

## Run locally

Requirements: Node.js 20+, a Supabase project, and API keys for Groq, Google Maps/Places, Yelp, Tavily, Upstash and Stripe (test mode).

```bash
npm install
cp .env.example .env      # then fill in your own keys
npm run dev               # Express API on :3000 + Vite on :5173
```

The Supabase tables used are `profiles`, `user_preferences`, `merchant_offers`, `saved_offers` and `community_offers`.

## Deploy

Configs are included for **Netlify** (`netlify.toml`, functions in `api/`), **Vercel** (`vercel.json`) and **Railway** (`npm start` runs `server.js` and serves `dist/`). Set the same environment variables in the host's dashboard.
