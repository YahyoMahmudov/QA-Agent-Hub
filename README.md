# QA Agent Hub

An AI-powered QA dashboard for testing the [SauceDemo](https://www.saucedemo.com) web shop.

**Live site:** https://qa-agent-hub-psi.vercel.app

## What it does

- **Runs automated tests:** a Playwright suite covering login, cart, checkout and edge cases.
- **Scrapes page content:** collects text and images from the site for review.
- **Tracks defects:** logs issues and review pins, with Gemini AI helping to triage them.
- **Shows results on a dashboard:** test runs and issues in one place, in light or dark mode.

## Built with

React, Vite and Tailwind (frontend), Express (API), Supabase (database), Google Gemini (AI), deployed on Vercel.

## Run it locally

```bash
npm install
cp .env.example .env   # add your GEMINI_API_KEY, SUPABASE_URL and SUPABASE_SECRET_KEY
npm run dev            # web on http://localhost:3000, API on port 8787
```

Run the tests with `npm run test:e2e`.
