# MedScope

Frontend for a heart-disease risk prediction service. A user signs up, enters medical data, gets a cardiovascular risk score, and can export the result as a PDF report.

**Live demo:** currently offline (the previous Vercel deployment was removed). Run it locally with the steps below.

## Features

- **Accounts.** Signup, login, forgot password and reset password. The token is kept client-side; a 401 from the API clears it and redirects to `/login` (`src/lib/api.ts`).
- **Risk prediction.** Prediction flow with risk thresholds and the score clamped to 0-100.
- **Records.** Dedicated pages for medical records and echo video under `src/app/services`.
- **Report export.** PDF report generated in the browser with jsPDF.
- **UI.** Tailwind CSS, Radix dropdown and navigation menu primitives, Framer Motion, lucide icons, responsive layout.

## Stack

Next.js (App Router) · TypeScript · Tailwind CSS · TanStack Query · axios · Zod · jsPDF · Framer Motion

## Data

The app talks to a hosted prediction API at `heartdisease-ivory.vercel.app/api/v1` through an axios client with a request interceptor that attaches the bearer token.

## Run locally

```bash
npm install
npm run dev
```

Open http://localhost:3000. The API base URL is set in `src/lib/api.ts`.

## Known issues

- `src/app/forgot-password` and `src/app/forgotPassword` are two separate routes for the same screen.
- The Vercel deployment was removed, so there is no live demo.
