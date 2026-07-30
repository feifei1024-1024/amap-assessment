# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

肝癌 aMAP 风险评估 — a single-page health risk assessment tool that computes liver cancer risk using the aMAP model (Fan R, et al. J Hepatol. 2020). The tool collects patient demographics and blood biomarkers, calculates a 0-100 risk score, and submits results to Feishu (Lark) for notification and data persistence.

## Three Directories, Three Stages

The repo contains three copies of the same app at different evolution stages. **`amap-assessment/` is the primary working copy.** The other two are snapshots from different deployment phases and may diverge in configuration (webhook URLs, proxy endpoints, GET vs POST submission logic). When making changes, focus on `amap-assessment/` and propagate to the others only if needed.

| Directory | Role |
|-----------|------|
| `amap-assessment/` | Main development copy. Contains the worker proxy code and setup docs. |
| `amap-build/` | Snapshot using GET-based proxy submission to avoid CORS preflight. |
| `amap-deploy/` | Snapshot using POST-based proxy submission with dual-channel (webhook + bitable). |

## aMAP Scoring Formula

```
score = [(0.06 × age + 0.89 × sex + 0.48 × (0.66 × log10(tbil) - 0.085 × alb) - 0.01 × plt) + 7.4] / 14.77 × 100
```

- `sex`: 1 = male, 0 = female
- `tbil`: total bilirubin in μmol/L
- `alb`: albumin in g/L
- `plt`: platelet count in ×10⁹/L
- Result clamped to 0-100, rounded to 1 decimal place

**Risk stratification:**
- Score < 50: 低风险 (low risk, annual incidence <0.2%)
- Score 50-60: 中风险 (medium risk, annual incidence 0.4%-1.0%)
- Score > 60: 高风险 (high risk, annual incidence 1.6%-4.0%)

## Architecture: Dual-Channel Feishu Submission

The app sends results through two independent channels (non-blocking, fire-and-forget):

1. **Feishu Group Bot Webhook** — real-time interactive card notification posted to a Feishu group chat. Configured via the `?hook=` URL parameter or a hardcoded `DEFAULT_WEBHOOK`.

2. **Feishu Bitable (多维表格)** — persistent record written to a Feishu spreadsheet via a Cloudflare Worker proxy (`amap-assessment/proxy/worker.js`). The proxy exists because browsers cannot call Feishu APIs directly (CORS + auth). Configured via the `?proxy=` URL parameter or a hardcoded `DEFAULT_PROXY`.

The Worker proxy (`worker.js`) runs on Cloudflare Workers (free tier) and:
- Authenticates with Feishu using App ID/Secret to get a tenant access token
- Creates records in a Feishu Bitable via the Feishu Open API
- Also sends a Feishu group card notification (duplicating channel 1 server-side)
- Exposes endpoints: `/health`, `/api/records`, `/api/submit` (POST), `/api/submit-get` (GET), `/api/submit-all` (GET, writes bitable + sends webhook), `/api/test-write` (GET)

## No Build Tools

This is pure static HTML/CSS/JS with no framework, no package.json, no bundler. The Worker (`worker.js`) is deployed via Cloudflare's dashboard or `npx wrangler deploy` from the `proxy/` directory.

- To serve locally: open any `index.html` in a browser, or use `python3 -m http.server` or `npx serve .` in the target directory.
- To deploy the Worker: `cd amap-assessment/proxy && npx wrangler deploy` (see `SETUP.md` for full walkthrough).

## Key Files

- `amap-assessment/index.html` — Main assessment page. All HTML, CSS, and JS in a single file. Contains the aMAP formula, form validation, result rendering (score + gauge + advice), and dual-channel submission logic.
- `amap-assessment/proxy/worker.js` — Cloudflare Worker. Feishu API proxy for writing to Bitable and sending webhook notifications. Note: contains hardcoded Feishu credentials — do not commit to public repos.
- `amap-assessment/SETUP.md` — Complete setup guide for configuring the Feishu Bitable, creating a Feishu app, deploying the Worker, and wiring everything together.
- `amap-assessment/proxy/wrangler.toml` — Cloudflare Wrangler config for the Worker.

## JS Bug in amap-assessment/index.html

The `submitResultData` function call on ~line 969 is made before the function is defined (function definition appears later in the IIFE). The `amap-build/` and `amap-deploy/` copies have this fixed with a proper `submitResultData` function definition placed before the form submit handler. When editing the assessment page, reference the build/deploy copies for the corrected submission flow.
