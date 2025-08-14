## Deploy to Vercel
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2F%2Fsubhankiani4570-labGlobal-autos-valuation)

# Global Autos MK — Trade Valuation Lead Site

Instant **trade valuation** (25% dealer reduction) + send the lead to **Global Autos MK** by email.

## Features
- Enter registration → fetch **MOT/Tax** + basic details (DVLA/DVSA).
- Enter mileage/condition → get **Retail** and **Trade** valuation (Trade = Retail × 0.75).
- Click **Send to Global Autos MK** → lead is emailed instantly via SMTP (Nodemailer).
- Optional: Pro report & Stripe (stubbed).

## Quick Start
```bash
# 1) Unzip and enter folder
npm install

# 2) Copy env and fill values
cp .env.example .env
# Edit .env: add your SMTP user/pass and GLOBAL_AUTOS_EMAIL
# If you don't have DVLA/DVSA keys yet, leave MOCK_MODE=true

# 3) Run
npm run dev
# Open http://localhost:3000
```

### Environment
- `MOCK_MODE=true` uses safe mock data for MOT/tax and valuation.
- Set `GLOBAL_AUTOS_EMAIL` to the Global Autos MK address.
- SMTP: use Gmail (with App Password) or your provider.

### Notes
- UK **owner count** and **accident/finance/stolen** data are not available from free public APIs.
  For production you’ll need paid providers (e.g., HPI, Experian).

## Deploy
- Works on any Node host (Render, Railway, Fly.io, VPS).
- Ensure `.env` is set in your host and SMTP is allowed.
