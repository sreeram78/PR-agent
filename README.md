# A&P PR Agent — Marketing Finance Intelligence Platform

> A zero-dependency, single-file web application for Marketing Finance teams — PR lifecycle management, SAP KOB1/FAGLL03 integration, interactive analytics dashboards, and a floating AI co-pilot powered by Claude.

[![GitHub Pages](https://img.shields.io/badge/demo-GitHub%20Pages-brightgreen?logo=github)](https://your-org.github.io/ap-pr-agent)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Single File](https://img.shields.io/badge/architecture-single%20file-orange)](src/index.html)
[![No Dependencies](https://img.shields.io/badge/dependencies-none-success)](src/index.html)

---

## ✨ What it does

| Capability | Description |
|---|---|
| **Purchase Requests** | Full PR lifecycle — draft → 3-level approval → finance sign-off |
| **SAP Integration** | KOB1 (Internal Orders) + FAGLL03 (GL Actuals) upload with auto-matching |
| **Invoices & Actuals** | Invoice tracking, payment status, accruals, overdue alerts |
| **AOP Planning** | Annual budget by category with quarterly phasing |
| **Anomaly Detection** | Live portfolio scan — critical/warning/info alerts with expandable drill-down |
| **Spend Forecast** | FY projection with SVG trend line, confidence band, and 4 analysis tabs |
| **Vendor Intelligence** | Risk scoring, concentration heatmap, category/region breakdown |
| **Executive Summary** | CFO-ready summary with health scorecard and budget waterfall |
| **AI Co-pilot** | Floating chatbot (Claude) with live portfolio context and multi-turn memory |
| **Multi-currency** | INR, USD, EUR, GBP, AED, SGD — switch any time |

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/your-org/ap-pr-agent.git
cd ap-pr-agent

# Open directly — no server required
open src/index.html          # macOS
start src/index.html         # Windows
xdg-open src/index.html      # Linux
```

**Or serve locally:**
```bash
python3 -m http.server 8080
# visit http://localhost:8080/src/
```

**Or deploy to GitHub Pages** — push to `main`, Pages auto-deploys via the included workflow.

---

## 📁 Repository Structure

```
ap-pr-agent/
├── src/
│   └── index.html              ← Entire application (single file, ~250KB)
├── docs/
│   ├── SAP_UPLOAD_GUIDE.md     ← KOB1 & FAGLL03 export instructions
│   ├── DATA_MODEL.md           ← TypeScript interfaces & function reference
│   └── CUSTOMISATION.md        ← How to adapt categories, regions, currencies
├── .github/
│   └── workflows/
│       └── deploy.yml          ← GitHub Pages auto-deploy on push to main
├── CHANGELOG.md
├── LICENSE                     ← MIT
└── README.md
```

---

## 🏗️ Architecture

Everything lives in `src/index.html`. There is no build step, no bundler, no npm.

```
┌─────────────────────────────────────────────────────┐
│                   src/index.html                    │
│  ┌──────────┐  ┌────────────┐  ┌─────────────────┐ │
│  │  <style> │  │   <body>   │  │    <script>     │ │
│  │ CSS vars │  │ HTML shell │  │  All app logic  │ │
│  │ + layout │  │ + modals   │  │  Data / State   │ │
│  └──────────┘  └────────────┘  │  Views / Router │ │
│                                │  SAP parser     │ │
│                                │  AI chatbot     │ │
│                                └─────────────────┘ │
└─────────────────────────────────────────────────────┘
```

### Key design decisions
- **All amounts stored in INR internally** — converted to the selected display currency via `fmt(inr)` at render time
- **Client-side only** — no backend, no cookies, no localStorage. State lives in JS variables for the session
- **SAP CSV auto-parser** — detects tab vs comma delimiter, maps SAP column names to internal fields, deduplicates by Document Number
- **Routing** — hash-free SPA: `go(view)` sets `curView` and calls `render()` which calls the appropriate `vXxx()` function

---

## 🗂️ Navigation

```
Navigation
├── ◈  Dashboard                 Main overview + finance panel
├── ⚠  Anomaly Detection         Interactive alerts (search, sort, expand)
├── 📈  Spend Forecast            SVG trend line + 4 analysis tabs
├── 🏢  Vendor Intelligence       Risk heatmap + category / region tabs
└── 📋  Executive Summary         Health scorecard + budget waterfall

Requests
├── ≡  All Requests
├── ○  My Requests
├── ⧗  Pending Approval
├── ✓  Approved
└── ✕  Rejected

SAP Finance
├── ▽  Invoices & Actuals
├── ◆  KOB1 — PO Orders
├── ◆  FAGLL03 — GL Actuals
└── ≈  Reconciliation

Planning
├── ▲  Annual Plan (AOP)
├── ≈  Budget vs AOP
├── ◆  Regions
└── ▪  Categories
```

---

## 🔗 SAP Integration

### KOB1 Export Steps
1. Run `KOB1` → set order range + date range → **Execute (F8)**
2. **List → Export → Local File → Spreadsheet**
3. Upload via the modal (drag-drop or browse) or paste directly

### FAGLL03 Export Steps
1. Run `FAGLL03` → set Company Code + GL accounts + date range → **Execute**
2. **List → Export → Spreadsheet**

### Auto-matching
Records are matched to PRs via **WBS/Order number** (exact match, case-insensitive) or **Cost Centre**. A Clearing Document field in FAGLL03 automatically sets the invoice status to `paid`.

### Column Mapping (auto-detected)

| SAP Name | Internal Field | Notes |
|---|---|---|
| Order / WBS Element / Aufnr | `wbs_order` | PR matching key |
| Cost Element / Kstar | `gl_code` | |
| Name / Lifnr | `vendor` | |
| Actual Costs / Betrag / Amount in LC | `amount` | Strips symbols/commas |
| Posting Date / Budat | `date` | |
| Document No / Belnr | `doc_num` | Deduplication key |
| Period / Poper | `month_num` | 1–12 |
| Cost Center / Kostl | `cost_centre` | PR matching fallback |
| Assignment / Zuonr | `wbs_order` | FAGLL03 WBS ref |
| Clearing Document / Augbl | `clearing_doc` | Presence = paid |
| Due Date / Nfaell | `due_date` | Overdue detection |
| Text / Sgtxt | `notes` | |

---

## 🤖 AI Co-pilot

The floating **✦** button (bottom-right) opens a chat powered by Claude (Anthropic API).

Every message automatically injects your **live portfolio snapshot**:
- AOP budget, committed spend %, invoice coverage, payment rate
- Overdue and queried invoice details
- Pending PRs with amounts and vendors
- Top categories and vendors by spend

**Quick prompts** (one click):
- Budget status · Overdue invoices · Top risks
- Vendor concentration · AOP utilisation · Payment rate health

The conversation is **multi-turn** — Claude remembers context within the session.

> **Note:** Requires Anthropic API access. The app calls `https://api.anthropic.com/v1/messages` directly from the browser. For production use, route through a backend proxy to keep your API key private.

---

## 📊 Anomaly Detection Logic

| Check | Severity | Trigger |
|---|---|---|
| AOP exceeded | 🔴 Critical | Committed > 100% of AOP |
| AOP near limit | 🟡 Warning | Committed > 85% |
| Category over allocation | 🔴 Critical | Category spend > AOP alloc |
| Category near allocation | 🟡 Warning | Category spend > 85% of alloc |
| Category invoiced, none paid | 🔵 Info | Invoiced > 0 but actuals = 0 |
| Overdue invoices | 🔴 Critical | Past due date, not paid |
| Queried invoices | 🟡 Warning | Any queried status |
| Vendor concentration | 🟡 Warning | Single vendor > 25% of total |
| Low invoice coverage | 🟡 Warning | Invoiced < 40% of committed |
| Low payment rate | 🟡 Warning | Actuals < 50% of invoiced |
| Regional concentration | 🟡 Warning | Single region > 60% of AOP |
| Region no-spend | 🔵 Info | Zero approved PRs |
| Approval backlog | 🔵 Info | ≥ 3 pending PRs |

---

## ⚙️ Customisation

All configuration is at the top of `src/index.html` — no build step required.

### Currencies
```javascript
const CURRENCIES = {
  INR: { sym:'₹', rate:1, locale:'en-IN' },
  USD: { sym:'$', rate:0.012, locale:'en-US' },
  // add your own…
};
```

### A&P Categories
```javascript
const CATS = [
  { id:'digital', em:'📱', label:'Digital Media' },
  // modify or add categories…
];
```

### Region Hierarchy
```javascript
const RT = [
  { id:'na', label:'North America', icon:'🌎', children:null },
  { id:'intl', label:'International', icon:'🌍', children:[
    { id:'europe', label:'Europe', icon:'🇪🇺', children:[
      { id:'cee', label:'Central & Eastern Europe', icon:'🏛️' },
      // add sub-regions…
    ]},
  ]},
];
```

### AOP Budget Presets
```javascript
const PRESETS = {
  digital:  { 'Digital Media':28, 'Events':8, … },
  balanced: { 'Digital Media':18, 'Events':8, … },
  brand:    { 'Digital Media':13, 'TV / Radio':18, … },
};
```

### Add a new view
```javascript
// 1. Add nav link in HTML
<div class="si" id="nav-myview" onclick="go('myview')">My View</div>

// 2. Add route in render()
else if (curView === 'myview') mv.innerHTML = vMyView();

// 3. Write the view function
function vMyView() {
  return `<div class="tb">...</div><div class="ct">...</div>`;
}
```

---

## 🚢 Deployment

### GitHub Pages (included, recommended)

The workflow at `.github/workflows/deploy.yml` deploys automatically on every push to `main`.

**Enable once:**
1. Go to `Settings → Pages`
2. Set **Source** to `GitHub Actions`
3. Push to `main` — done

### Other platforms

```bash
# Netlify — drag-and-drop src/ at app.netlify.com
# Vercel
vercel --public src/

# AWS S3 static hosting
aws s3 sync src/ s3://your-bucket/ --acl public-read

# Azure Static Web Apps / any nginx / any CDN
# Just serve src/index.html
```

---

## 🤝 Contributing

1. Fork → create branch (`git checkout -b feat/my-feature`)
2. All changes go in `src/index.html`
3. Test in Chrome, Firefox, Safari
4. Update `CHANGELOG.md`
5. Open a pull request

**Coding conventions:**
- Use CSS custom properties (`var(--ink)`, `var(--accent)`) for all colours
- Amounts always stored in INR, displayed via `fmt(inr)`
- New views: add `vViewName()` function + route in `render()` + nav entry

---

## 📄 Changelog

See [CHANGELOG.md](CHANGELOG.md).

---

## 📝 License

[MIT](LICENSE) — free for commercial and personal use.

---

*No build tools. No dependencies. No backend. Just open and use.*
