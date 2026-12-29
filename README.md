# Korea Customs Service Exchange Rates API — kcs-exchange-rate

[![npm version](https://img.shields.io/npm/v/kcs-exchange-rate.svg)](https://www.npmjs.com/package/kcs-exchange-rate)
[![license](https://img.shields.io/npm/l/kcs-exchange-rate.svg)](https://github.com/AllRates-Today/kcs-exchange-rate/blob/main/LICENSE)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://www.npmjs.com/package/kcs-exchange-rate)
[![TypeScript](https://img.shields.io/badge/TypeScript-types%20included-3178C6.svg)](https://www.typescriptlang.org/)
[![USD/KRW today](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fkcs%3Fsource%3DUSD%26target%3DKRW&query=%24.rate&label=USD%2FKRW%20official%2C%20Korea%20Customs%20Service&color=0A7E8C&cacheSeconds=3600)](https://allratestoday.com/tax-authority-rates-api/kcs/)
[![rate date](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fkcs%3Fsource%3DUSD%26target%3DKRW&query=%24.rate_date&label=rate%20date&color=555&cacheSeconds=3600)](https://allratestoday.com/tax-authority-rates-api/kcs/)

**Official Korea Customs Service (South Korea) weekly exchange rates for Node.js and TypeScript. The published tax authority rates behind tax filings, customs valuations, audits, and compliant invoicing — not market estimates, but the numbers Korea Customs Service itself prints, every week.**

## 🚀 Why this client?

- 🏛️ **Official rates** — Korea Customs Service's own table, with the publisher's own `rate_date` on every response
- 📅 **History back to 1995** — point-in-time tables and daily series for any past date
- 🔀 **Official vs derived, always flagged** — computed inverse/cross pairs carry `derived: true`, never mixed with official prints
- ⚡ **Zero dependencies** — pure ESM + CJS over global `fetch`; Node 18+, Bun, Deno, and edge runtimes
- 🔷 **Type-safe** — full TypeScript definitions shipped with the package
- 🧾 **Compliance-grade metadata** — `rate_type`, publication date, and source disclaimer on every response

> **Official rate, not mid-market:** every value here is a number Korea Customs Service itself published, fixed once printed and carrying the tax authority's own `rate_date` — what filings and audits require. Need the live mid-market rate for pricing or display instead? Use the [mid-market API](https://allratestoday.com/docs/) or [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk). The two can diverge by several percent.

## 🔑 Get your API key

Get a free API key at [allratestoday.com/register](https://allratestoday.com/register) — no credit card required. Latest rates are on every plan, including free.

## 📈 Latest official table

[![Latest Korea Customs Service table](https://allratestoday.com/api/open/central-bank/kcs/table.svg)](https://allratestoday.com/tax-authority-rates-api/kcs/)

The image is rendered live from the keyless endpoint, so it follows the tax authority's publications on npm and on GitHub alike without a new release. The same table as text is folded below for search and copy-paste: on GitHub [a daily Action](.github/workflows/daily-table.yml) refreshes it whenever the tax authority publishes a new table; on npm it is as of the package's publish date.

<!-- daily-table:start -->
<details>
<summary>Table as text: published 2026-12-27 by Korea Customs Service — 114 rates, first 60 shown. Updated 2026-12-27.</summary>

| Base | Quote | Type | Rate |
| --- | --- | --- | ---: |
| AED | KRW | export | 364.44 |
| AED | KRW | import | 364.44 |
| ARS | KRW | export | 0.82 |
| ARS | KRW | import | 0.82 |
| AUD | KRW | export | 868.64 |
| AUD | KRW | import | 868.64 |
| BDT | KRW | export | 10.7 |
| BDT | KRW | import | 10.7 |
| BHD | KRW | export | 3550.24 |
| BHD | KRW | import | 3550.24 |
| BND | KRW | export | 1028.48 |
| BND | KRW | import | 1028.48 |
| BRL | KRW | export | 236.62 |
| BRL | KRW | import | 236.62 |
| CAD | KRW | export | 931.05 |
| CAD | KRW | import | 931.05 |
| CHF | KRW | export | 1544.83 |
| CHF | KRW | import | 1544.83 |
| CLP | KRW | export | 1.32 |
| CLP | KRW | import | 1.32 |
| CNY | KRW | export | 199.46 |
| CNY | KRW | import | 199.46 |
| COP | KRW | export | 0.39 |
| COP | KRW | import | 0.39 |
| CZK | KRW | export | 58.46 |
| CZK | KRW | import | 58.46 |
| DKK | KRW | export | 191.36 |
| DKK | KRW | import | 191.36 |
| EGP | KRW | export | 24.82 |
| EGP | KRW | import | 24.82 |
| ETB | KRW | export | 8.28 |
| ETB | KRW | import | 8.28 |
| EUR | KRW | export | 1430.5 |
| EUR | KRW | import | 1430.5 |
| FJD | KRW | export | 576.21 |
| FJD | KRW | import | 576.21 |
| GBP | KRW | export | 1709.75 |
| GBP | KRW | import | 1709.75 |
| HKD | KRW | export | 170.85 |
| HKD | KRW | import | 170.85 |
| HUF | KRW | export | 3.91 |
| HUF | KRW | import | 3.91 |
| IDR | KRW | export | 0.0727 |
| IDR | KRW | import | 0.0727 |
| ILS | KRW | export | 403.12 |
| ILS | KRW | import | 403.12 |
| INR | KRW | export | 14.46 |
| INR | KRW | import | 14.46 |
| JOD | KRW | export | 1887.84 |
| JOD | KRW | import | 1887.84 |
| JPY | KRW | export | 8.2757 |
| JPY | KRW | import | 8.2757 |
| KES | KRW | export | 10.28 |
| KES | KRW | import | 10.28 |
| KHR | KRW | export | 0.33 |
| KHR | KRW | import | 0.33 |
| KWD | KRW | export | 4315.58 |
| KWD | KRW | import | 4315.58 |
| KZT | KRW | export | 2.89 |
| KZT | KRW | import | 2.89 |

</details>

[Full table on the Korea Customs Service rates page](https://allratestoday.com/tax-authority-rates-api/kcs/) · Source: [Official rates published by KCS, served by AllRatesToday](https://allratestoday.com/tax-authority-rates-api/kcs/). Rates are as printed by the tax authority; AllRatesToday is not affiliated with it.
<!-- daily-table:end -->

## 📦 Installation

```bash
npm install kcs-exchange-rate
```

```bash
yarn add kcs-exchange-rate
```

```bash
pnpm add kcs-exchange-rate
```

Requires Node 18+ (global `fetch`); also runs on Bun, Deno and edge runtimes. Also published under the org scope as [`@allratestoday/kcs-exchange-rate`](https://www.npmjs.com/package/@allratestoday/kcs-exchange-rate) — same code, same versions.

## 🏁 Quick start

```js
import { getRate } from 'kcs-exchange-rate';

const pair = await getRate('USD', 'KRW', { apiKey: 'art_live_...' });
console.log(pair.rate, pair.rate_date); // the official Korea Customs Service rate, on the tax authority's own date
```

## 📚 API reference

- [Latest pair rate](#latest-pair-rate) — one pair from the latest official table
- [Full official table](#full-official-table) — everything the tax authority printed, in one call
- [Table for a date](#table-for-a-date) — the official table for an invoice or filing date
- [Daily time series](#daily-time-series) — one pair across a date range

---

### Latest pair rate

Free plan and up. Pairs the tax authority does not print directly are resolved from its table and flagged (see *Official vs derived rates* below).

```js
const pair = await getRate('USD', 'KRW', { apiKey: 'art_live_...' });
```

**Response:**

```javascript
{
  bank: 'kcs',
  name: 'Korea Customs Service',
  rate_date: '2026-11-22',   // Korea Customs Service's own publication date
  source: 'USD',
  target: 'KRW',
  rate: 1333.88,
  rate_type: 'export',
  derived: false,
  method: 'published',
  disclaimer: 'Official rates as published by the named central bank. On weekends/holidays the most recent published rate_date is returned.'
}
```

### Full official table

Free plan and up. The complete table for the latest publication date.

```js
import { getLatestRates } from 'kcs-exchange-rate';

const table = await getLatestRates({ apiKey: 'art_live_...' });
console.log(table.rate_date, table.rates.length);
```

**Response:**

```javascript
{
  bank: 'kcs',
  name: 'Korea Customs Service',
  rate_date: '2026-11-22',
  rates: [
    { "base": "USD", "quote": "KRW", "type": "export", "value": 1333.88 },
    { "base": "USD", "quote": "KRW", "type": "import", "value": 1333.88 },
    // … the rest of the official table (57 currencies vs KRW)
  ],
  disclaimer: '…'
}
```

### Table for a date

Medium plan and up. The official table for any date since 1995 — weekends and holidays return the most recent published date, flagged via `published_on_requested_date`, which is exactly the in-force rate a filing needs.

```js
import { getRatesForDate } from 'kcs-exchange-rate';

const day = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...' });
// Optionally narrow to one pair:
const one = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...', source: 'USD', target: 'KRW' });
```

**Response:**

```javascript
{
  bank: 'kcs',
  requested_date: '2026-06-30',
  rate_date: '2026-06-30',                // the date actually published
  published_on_requested_date: true,      // false when a weekend/holiday fell back
  rates: [ /* the full table for that date */ ],
  disclaimer: '…'
}
```

### Daily time series

Medium plan and up. One resolved rate per publication date — ready for charting, revaluation runs, or audit workpapers.

```js
import { getHistory } from 'kcs-exchange-rate';

const series = await getHistory(
  { source: 'USD', target: 'KRW', from: '2026-01-01', to: '2026-11-22' },
  { apiKey: 'art_live_...' }
);
```

**Response:**

```javascript
{
  bank: 'kcs',
  source: 'USD',
  target: 'KRW',
  from: '2026-01-01',
  to: '2026-11-22',
  count: 152,
  rates: [
    // one entry per publication date
    { date: '2026-11-22', rate: 1333.88, rate_type: 'export', derived: false, method: 'published' },
    // …
  ],
  disclaimer: '…'
}
```

Pass `{ symbol: 'USD' }` instead of `source`/`target` to get the raw published rows for one currency (all rate types, no pair resolution).

---

## 🗺️ Currencies covered

Korea Customs Service currently publishes rates covering **57 currencies** against the KRW (as of the latest table):

🇦🇪 `AED` · 🇦🇷 `ARS` · 🇦🇺 `AUD` · 🇧🇩 `BDT` · 🇧🇭 `BHD` · 🇧🇳 `BND` · 🇧🇷 `BRL` · 🇨🇦 `CAD` · 🇨🇭 `CHF` · 🇨🇱 `CLP` · 🇨🇳 `CNY` · 🇨🇴 `COP` · 🇨🇿 `CZK` · 🇩🇰 `DKK` · 🇪🇬 `EGP` · 🇪🇹 `ETB` · 🇪🇺 `EUR` · 🇫🇯 `FJD` · 🇬🇧 `GBP` · 🇭🇰 `HKD` · 🇭🇺 `HUF` · 🇮🇩 `IDR` · 🇮🇱 `ILS` · 🇮🇳 `INR` · 🇯🇴 `JOD` · 🇯🇵 `JPY` · 🇰🇪 `KES` · 🇰🇭 `KHR` · 🇰🇼 `KWD` · 🇰🇿 `KZT` · 🇱🇰 `LKR` · 🇱🇾 `LYD` · 🇲🇲 `MMK` · 🇲🇳 `MNT` · 🇲🇴 `MOP` · 🇲🇽 `MXN` · 🇲🇾 `MYR` · 🇳🇴 `NOK` · 🇳🇵 `NPR` · 🇳🇿 `NZD` · 🇴🇲 `OMR` · 🇵🇭 `PHP` · 🇵🇰 `PKR` · 🇵🇱 `PLN` · 🇶🇦 `QAR` · 🇷🇴 `RON` · 🇷🇺 `RUB` · 🇸🇦 `SAR` · 🇸🇪 `SEK` · 🇸🇬 `SGD` · 🇹🇭 `THB` · 🇹🇷 `TRY` · 🇹🇼 `TWD` · 🇺🇸 `USD` · 🇺🇿 `UZS` · 🇻🇳 `VND` · 🇿🇦 `ZAR`

## 🏛️ Source

The weekly customs exchange rates the Korea Customs Service fixes for each Sunday-to-Saturday week: an import (taxable, 과세) rate and an export rate in won per foreign currency. The import rate converts foreign-currency values into won for the customs value and the duties and VAT on import declarations, and the export rate is used on export declarations.

- Publisher's own page: [Weekly customs exchange rates (UNIPASS 주간환율)](https://unipass.customs.go.kr/csp/index.do) · [unipass.customs.go.kr](https://unipass.customs.go.kr/)
- Publication: every week; the exact schedule, freshness status and any current delay are on the [Korea Customs Service rates page](https://allratestoday.com/tax-authority-rates-api/kcs/)
- Values are stored unmodified, with the publisher's own `rate_date` on every row — see the [methodology](https://allratestoday.com/official-rates-methodology/)

## 🧭 Reading the numbers

- `value` is always **quote currency per 1 unit of base currency** (`base: "EUR", quote: "USD", value: 1.15` means 1 EUR = 1.15 USD).
- Korea Customs Service quotes **KRW per 1 unit of foreign currency** (e.g. `base: "USD", quote: "KRW"` means KRW per one US dollar).
- Need the other way round? Ask `getRate(target, source)` and the API inverts or crosses for you, flagged `derived: true` — never divide a published rate yourself in a compliance workflow.
- `rate_type` tells you which of the tax authority's series a row belongs to (`export` here); some publishers print buy/sell or several fixings for the same pair.

## 🧩 ERP & accounting systems

Loading the official Korea Customs Service rate into an accounting system is a supported workflow, not a hack. Step-by-step guides with the direction each system expects:

- [Dynamics 365 Business Central](https://allratestoday.com/docs/integrations/business-central/) — built-in Currency Exchange Rate Service, no code
- [Xero](https://allratestoday.com/docs/integrations/xero/) · [QuickBooks Online](https://allratestoday.com/docs/integrations/quickbooks/) · [SAP S/4HANA and ECC](https://allratestoday.com/docs/integrations/sap/) · [Odoo](https://allratestoday.com/docs/integrations/odoo/)

The same keyed endpoints return `?format=csv`, `?format=xml` and `?format=xlsx`, and accept the key as `?api_key=` on the URL for importers that cannot send headers:

```bash
curl "https://allratestoday.com/api/v1/central-bank/kcs/latest?format=xml&api_key=art_live_..."
```

## 🤖 AI agents

- MCP server: `npx -y @allratestoday/central-bank-mcp` (stdio) or the hosted endpoint `https://allratestoday.com/api/mcp` — tools for official rates, history, cross-bank comparison and publication calendars
- Already using the general SDK or MCP server? Since 2026-10-01 [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk) 1.4+ has `officialRates('kcs')` and [`@allratestoday/mcp-server`](https://www.npmjs.com/package/@allratestoday/mcp-server) 0.6+ has a `get_official_rates` tool — both return this source's latest table with no key, so you can add it without a second dependency
- Claude Code plugin (no key): `/plugin marketplace add AllRates-Today/claude-code-plugin` then `/plugin install allratestoday@allratestoday` — bundles both MCP servers plus an `/official-rate kcs ...` command
- Evaluating? Agents can self-issue a trial key with no signup: `POST https://allratestoday.com/api/agent/keys` (send `Content-Type: application/json`) returns a 100-call key valid 7 days that covers the free-plan methods (latest table, pairs); dated tables and history need the [Medium plan or higher](https://allratestoday.com/pricing/). The MCP servers expose it as `request_trial_key`
- Machine-readable site guide: [llms.txt](https://allratestoday.com/llms.txt) · [for-ai-agents](https://allratestoday.com/for-ai-agents/)

## ⚖️ Official vs derived rates

If Korea Customs Service does not print a pair directly, the API resolves it from the tax authority's own table and says so — official and computed values are never confused:

| `method` | `derived` | Meaning |
| --- | --- | --- |
| `published` | `false` | The tax authority printed this pair directly |
| `inverse` | `true` | Computed as 1 ÷ the published opposite direction |
| `cross` | `true` | Computed via KRW from two published rates |

## 🛡️ Error handling

Errors are thrown as `Error` with `status` (HTTP code) and `body` (the API's JSON error) attached:

```js
try {
  const pair = await getRate('USD', 'XXX', { apiKey: 'art_live_...' });
} catch (err) {
  console.log(err.message); // human-readable reason
  console.log(err.status);  // e.g. 404
}
```

| Status | Meaning |
| ------ | ------- |
| — | Missing `apiKey` (thrown before any request) |
| `400` | Malformed date or parameters |
| `401` | Invalid API key |
| `403` | Endpoint needs the [Medium plan or higher](https://allratestoday.com/pricing/) (historical dates & series) |
| `404` | Pair or date range not covered by Korea Customs Service |
| `429` | Monthly quota exceeded |

## 🔷 TypeScript

Full definitions ship with the package — no `@types` install:

```ts
import type { LatestRates, PairRate, DatedRates, RateEntry, HistoryQuery, RequestOptions } from 'kcs-exchange-rate';
```

## 📦 CommonJS

```javascript
const { getRate } = require('kcs-exchange-rate');

getRate('USD', 'KRW', { apiKey: 'art_live_...' }).then((pair) => console.log(pair.rate));
```

## 💡 Quota tips

- Rates change once a week — cache the official table locally and a small monthly quota goes a long way.
- Every request counts toward your AllRatesToday quota, shared across all AllRatesToday endpoints on your key.

## 📖 Methods reference

| Method | Plan | Description |
| ------ | ---- | ----------- |
| `getRate(source, target, { apiKey })` | Free | Latest rate for one pair, resolved from the official table |
| `getLatestRates({ apiKey })` | Free | The tax authority's full latest official table |
| `getRatesForDate(date, { apiKey, source?, target? })` | Medium and up | The official table (or one pair) for a YYYY-MM-DD date |
| `getHistory({ symbol \| source+target, from?, to? }, { apiKey })` | Medium and up | Daily series since 1995 |

## 📥 Bulk data (no key)

Need the whole archive rather than an API call? The same official tables are mirrored daily as open data:

- Hugging Face: [AllRatesToday/central-bank-exchange-rates](https://huggingface.co/datasets/AllRatesToday/central-bank-exchange-rates) — one CSV per institution (`rates/kcs.csv`)
- Kaggle: [allratestoday/central-bank-exchange-rates](https://www.kaggle.com/datasets/allratestoday/central-bank-exchange-rates)
- Raw JSON on GitHub: `https://raw.githubusercontent.com/AllRates-Today/central-bank-exchange-rates/main/data/kcs/latest.json`

## 🔗 Links

- **Website:** [allratestoday.com](https://allratestoday.com)
- [Korea Customs Service rates page](https://allratestoday.com/tax-authority-rates-api/kcs/) — live table, publication cadence, FAQ
- [All tax authority sources](https://allratestoday.com/tax-authority-rates-api/) · [Full list of 141 central banks and 68 tax and customs authorities](https://allratestoday.com/central-bank-rates-api/institutions/) — one API, the same response shape for every source
- [Download central bank rates](https://allratestoday.com/download-central-bank-rates/) — every bank's latest table and history as Excel, CSV or JSON
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- [Package docs on the site](https://allratestoday.com/docs/sdk/kcs-exchange-rate/) · [ERP integration guides](https://allratestoday.com/docs/integrations/)
- [API documentation](https://allratestoday.com/docs/#central-bank) · [Interactive reference](https://allratestoday.com/api-reference/) · [Methodology](https://allratestoday.com/official-rates-methodology/)
- [Register (Free)](https://allratestoday.com/register) · [Dashboard](https://allratestoday.com/profile) · [Pricing](https://allratestoday.com/pricing/)
- [Status](https://allratestoday.com/status)
- [Postman collection](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [GitHub](https://github.com/AllRates-Today/kcs-exchange-rate)

## 📜 License

MIT
