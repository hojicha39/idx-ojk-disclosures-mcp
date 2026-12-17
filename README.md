# IDX Indonesia Disclosures & OJK Legal Entity Checker MCP

[![Apify Store](https://img.shields.io/badge/Apify%20Store-Listed-00C853?logo=apify)](https://apify.com/alpery/idx-ojk-disclosures-mcp)
[![MCP Remote](https://img.shields.io/badge/MCP-Streamable%20HTTP-blue)](https://mcp.apify.com/?tools=alpery/idx-ojk-disclosures-mcp)
[![IDX Indonesia Disclosures & OJK Legal Entity Checker MCP connector](https://glama.ai/mcp/connectors/com.apify.mcp/idx-indonesia-disclosures-and-ojk-legal-entity-checker/badges/score.svg)](https://glama.ai/mcp/connectors/com.apify.mcp/idx-indonesia-disclosures-and-ojk-legal-entity-checker)
[![License: MIT](https://img.shields.io/badge/Docs%20License-MIT-yellow.svg)](LICENSE)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-hojicha39-idx-ojk-disclosures-mcp-f0f5b812/badge.svg)](https://www.tensorblock.co/mcp/servers/github-hojicha39-idx-ojk-disclosures-mcp-f0f5b812)


Official **Indonesia Stock Exchange (IDX / BEI) Corporate Disclosures Feed** and **OJK / Satgas PASTI Licensed vs Illegal Fintech Entity Checker** exposed as a hosted remote **Model Context Protocol (MCP)** server and REST API on Apify.

Built for **fintech compliance teams**, **Indonesian equity analysts & quant pipelines**, **due-diligence bots**, and **AI agents** that need deterministic Indonesian regulatory data without LLM hallucinations.

- **Apify Store Page:** https://apify.com/alpery/idx-ojk-disclosures-mcp
- **Remote MCP Endpoint:** `https://mcp.apify.com/?tools=alpery/idx-ojk-disclosures-mcp`

---

## Quick Connect (MCP)

### Claude Code
```bash
claude mcp add --transport http idx-ojk-disclosures "https://mcp.apify.com/?tools=alpery/idx-ojk-disclosures-mcp"
```

### Cursor / VS Code / Claude Desktop (`mcp.json`)
```json
{
  "mcpServers": {
    "idx-ojk-disclosures": {
      "url": "https://mcp.apify.com/?tools=alpery/idx-ojk-disclosures-mcp"
    }
  }
}
```
*(Authenticate via Apify OAuth or pass `Authorization: Bearer <APIFY_TOKEN>`.)*

---

## Key Capabilities

- **IDX (BEI) Corporate Disclosures Monitor:** structured JSON feed of official IDX listed-company filings (dividends, RUPS/AGM, material facts, financial reports, ticker filtering such as `BBCA`, `BBRI`, `BMRI`, `BBNI`, `TLKM`).
- **OJK Licensed vs Illegal Entity Checker:** verifies fintech/P2P lending entities against OJK licensed registry & flags illegal lookalike apps from **Satgas PASTI** alerts with fuzzy matching and license numbers (e.g., `KEP-83/D.05/2019`).
- **Satgas PASTI Alert Feed:** structured regulatory warning records for automated KYC/KYB screening and compliance monitoring.

---

## Live One-Click Presets (Apify Saved Tasks)

1. [Indonesia Pinjol Legal/Ilegal OJK Checker](https://apify.com/alpery/idx-ojk-disclosures-mcp/examples/idx-ojk-disclosures-mcp-task)
2. [IDX Big-4 Banks Disclosures Monitor](https://apify.com/alpery/idx-ojk-disclosures-mcp/examples/idx-big-4-banks-disclosures-monitor)

---

## Pricing (Pay-Per-Event on Apify)

Pay only for the records/checks you run (free tier included for testing):
- **IDX Disclosure Record (`idx-record`):** `$2.00 / 1,000`
- **OJK Entity Legal/Illegal Check (`ojk-entity-check`):** `$5.00 / 1,000`
- **OJK Alert Record (`ojk-alert-record`):** `$2.00 / 1,000`
- **Actor Start (`apify-actor-start`):** `$0.005` per run
