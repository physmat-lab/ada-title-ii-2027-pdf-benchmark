<div align="center">

# 2027 ADA Title II Public PDF Accessibility Benchmark

**15 US Federal (`.gov`) & Public University (`.edu`) PDFs Audited Against ISO 14289-1 (PDF/UA-1) · 14/15 Fail · 22s veraPDF 1.30.4 Proof**

[![Interactive Leaderboard](https://img.shields.io/badge/Live_Leaderboard-15_Institutions-0E0E0E?style=for-the-badge&logoColor=5EEAD4)](https://physmatlab.com/ada-audit-2027.html)
[![Free Pre-Auditor](https://img.shields.io/badge/Zero--Upload_WASM-3.4_KB_Pre--Audit-0E0E0E?style=for-the-badge&logo=webassembly&logoColor=E5C185)](https://physmatlab.com/pdf-ada.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-0E0E0E?style=for-the-badge&logoColor=FAFAFA)](./LICENSE)

</div>

<p align="center">
  <img src="https://physmatlab.com/assets/ada_audit_2027_hero.png" alt="2027 ADA Title II Public PDF Accessibility Audit Benchmark" width="100%" />
</p>

## Executive Findings (Ahead of April 26, 2027 DOJ Deadline)

Public entities serving 50,000+ residents—including major US public university systems and municipal agencies—face mandatory WCAG 2.1 AA compliance by **April 26, 2027**. Using our zero-browser binary ISO 14289-1 scanner and independent **veraPDF 1.30.4**, we audited 15 public flagship documents:

| Benchmark Dimension | Measured Result |
| :--- | :--- |
| **Public PDFs Audited** | **15** flagship US `.gov` & `.edu` documents |
| **Structural Pre-Flight Failure Rate** | **14 / 15 fail** (`<90/100`, missing `StructTreeRoot`, `Lang`, `XMP pdfuaid`, or `Alt`) |
| **IRS Form W-9 Automated Repair** | **446 → 0** veraPDF 1.30.4 violations in **21.0 seconds** |
| **Bulk Site Crawl Cost (Apify)** | **`$0.02/PDF`** at 128 MB RAM (zero Chromium) |

## Instant Audit via Zero-Login MCP or Browser

```bash
curl -s -X POST https://api.physmatlab.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"audit_pdf_ada_compliance","arguments":{"url":"https://www.irs.gov/pub/irs-pdf/fw9.pdf"}}}'
```

- **Local Zero-Upload Pre-Audit + Free 1-Page Fix**: [physmatlab.com/pdf-ada.html](https://physmatlab.com/pdf-ada.html)
- **Full Teardown Report**: [Why 14 of 15 Official PDFs Fail PDF/UA-1](https://physmatlab.com/blog_ada_title_ii_2027_pdf.html)
- **Free n8n Bulk Workflow**: Included in this repo and downloadable at [physmatlab.com/ada-audit-2027.html](https://physmatlab.com/ada-audit-2027.html)

---

### Part of the PhysMat Lab Open-Core Ecosystem

- **Interactive Web Sandbox**: [Explore the Interactive 2027 ADA Leaderboard](https://physmatlab.com/ada-audit-2027.html)
- **Zero-Login 17-Tool MCP**: `https://api.physmatlab.com/mcp` ([Setup Guide](https://physmatlab.com/mcp.html))
- **Engineering Benchmarks & Journal**: [physmatlab.com/blog.html](https://physmatlab.com/blog.html)
- **Support & Commercial Licensing**: `hello@physmatlab.com` · `licensing@physmatlab.com`
