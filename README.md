# 2027 ADA Title II Public PDF Accessibility Benchmark (ISO 14289-1 / PDF/UA-1)

Ahead of the US Department of Justice **ADA Title II** mandatory digital accessibility deadline (**April 26, 2027**, covering public entities serving 50,000+ residents including nearly all major US public universities), this open dataset audits **15 flagship US federal (`.gov`), standards (`.org`), and Top US public university (`.edu`) PDFs** for objective ISO 14289-1 structural compliance markers.

- **Interactive Searchable Leaderboard:** https://physmatlab.com/ada-audit-2027.html
- **Free Zero-Upload Browser Audit + 1-Page Live veraPDF 1.30.4 Fix:** https://physmatlab.com/pdf-ada.html
- **Bulk Zero-Browser Website PDF Auditor (Apify, `$0.02/PDF`):** https://apify.com/grounded_nominee/pdf-ada-wcag-audit-mcp
- **Zero-Login Remote MCP Endpoint (17 tools including `audit_pdf_ada_compliance`):** `https://api.physmatlab.com/mcp`

## Headline Empirical Results (`data/ada_audit_2027_data.json`)

| Metric | Measured Result |
|---|---|
| Public `.gov` / `.edu` / `.org` PDFs Audited | **15** |
| Failing Structural PDF/UA-1 Pre-Flight (`< 90/100`) | **14 / 15 (93.3%)** |
| Critical Non-Compliant (`< 60/100`) | **2** — **NIST AI RMF 1.0 (`32/100`)**, **US DOJ ADA Small Business Guide (`45/100`)** |
| Sampled Top US Public Universities Failing | **5 / 5 (100%)** — UF (`72`), Georgia Tech (`80`), UIUC (`80`), UMD (`82`), UC Berkeley (`85`) |
| Legacy Font `/CIDSet` Trap (Clause 7.21.4.2-2) | **100%** of audited SEC forms (`10-K`, `8-K`, `S-1`) |

## Automated Structural Remediation Benchmark (Independent `veraPDF 1.30.4`)

Manual agency PDF remediation averages `$4–$25/page`. Deterministic automated structural remediation clears 80–95% of mechanical tag-tree, XMP metadata, and legacy font `/CIDSet` defects in ~22 seconds so human accessibility specialists can focus on nuanced screen-reader QA (NVDA / JAWS / VoiceOver):

- **IRS Form W-9 (6 pages):** `446` failed checks -> **`0` failed checks (`106/106 PASS`)** in **`21.0 s`**
- **SEC Form 10-K (19 pages):** `227` failed checks -> **`0` failed checks (`106/106 PASS`)** in **`22.8 s`**

> **Technical Scope Note:** Machine-verifiable ISO 14289-1 / veraPDF compliance does **not** replace human screen-reader verification for complex reading order or contextual image alt-text authoring.

## Ready-to-Import n8n Automation Workflow

Import `workflows/n8n_ada_pdf_compliance_template.json` directly into n8n to crawl any public `.gov` / `.edu` URL, audit linked PDFs via zero-browser Apify Actor, and route failing documents (`< 90/100`) into compliance alerts.

## License

MIT License — PhysMat Lab (https://physmatlab.com)
