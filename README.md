# Fieldora

[![Netlify Status](https://api.netlify.com/api/v1/badges/375ceaea-4f29-4301-bd98-e0997e3d01aa/deploy-status)](https://app.netlify.com/projects/fieldora-ingenium/deploys)

Fieldora is a business management workspace for keeping day-to-day sales, inventory, and property payments in one place. Its dashboard brings together activity across a hardware store, basic grains, and land sales, with dedicated tools for checkout, records, and reporting.

## App preview

![Fieldora sign-in screen](public/fieldora-login.png)

## What you can do

- **Review the business dashboard:** see sales and inventory summaries, category totals, cash flow, recent activity, low-stock alerts, and upcoming property payment commitments.
- **Manage hardware and grain inventory:** add and edit products, set prices and stock thresholds, monitor quantities, and register sales.
- **Run point of sale:** create hardware or grain invoices from available inventory, record payments, and generate invoice PDFs.
- **Track land and property payments:** associate properties with buyers, record payments, and follow balances and account status.
- **Find and analyze records:** browse sales and payment history, filter transactions, and view reports for sales, inventory, and business performance.
- **Work across screen sizes:** use the responsive workspace with desktop navigation and mobile navigation.

## Technology

- Next.js 16 and React 19
- TypeScript
- Material UI
- TanStack Query
- Vitest

## Getting started

Install dependencies and start the development server:

```bash
pnpm install
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) to view Fieldora.

To create and run a production build:

```bash
pnpm build
pnpm start
```
