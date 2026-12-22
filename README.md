# Real estate rental CRM (copy)

A React front end for managing rental units, owners, tenants, contracts and payments, in Arabic and English.

## Who made it

The front end is the work of [Miramaged889](https://github.com/Miramaged889); the original is
[Miramaged889/CRM-BILDINGS](https://github.com/Miramaged889/CRM-BILDINGS). This copy only adds an
example environment file, a redirect rule for Netlify and a favicon.

## What it does

- Pages for units, owners, tenants, payments, reports, a calendar, stock, and cities and districts
- Charts, and exports to PDF and Excel
- Light and dark theme

## Run it

You need Node.js 18 or newer.

```bash
git clone https://github.com/yousefmfawzy/CRM-BILDINGS.git
cd CRM-BILDINGS
npm install
npm run dev
```

Open http://localhost:3000. The pages need a separate backend, which is not part of this repository. Its
address is set in [src/services/api.js](src/services/api.js); change it there to use your own.

There are no automated tests.
