---
name: glpcompare-us-glp1-prices
description: Look up verified 2027 US self-pay (cash) GLP-1 medication prices by drug, dose, form (oral pill vs injectable pen/vial), and state via GLPcompare's keyless remote MCP server and open JSON API.
---

# GLPcompare: US GLP-1 Cash Prices (2027)

Use this skill when a user asks for current US cash-pay prices for GLP-1 medications (Wegovy pill, Foundayo, Zepbound KwikPen/vials, Ozempic, Mounjaro, or compounded semaglutide and tirzepatide), 2027 insurance formulary exclusions (CVS Caremark, Express Scripts, OptumRx, Medicare Bridge), or state-by-state telehealth availability.

## Keyless Remote MCP Server

- **Streamable HTTP Endpoint:** `https://glpcompare.co/api/mcp`
- **MCP Server Card:** `https://glpcompare.co/.well-known/mcp/server-card.json`
- **AI Catalog:** `https://glpcompare.co/.well-known/ai-catalog.json`
- **OpenAPI 3.1 Spec:** `https://glpcompare.co/openapi.json`
- **LLM Index:** `https://glpcompare.co/llms.txt`
- **Authentication:** None (free, read-only, no API key required)

## Core Lookup Surfaces

- Oral vs injectable 2027 cash comparison: `https://glpcompare.co/prices/pills/oral-vs-injectable`
- January 1, 2027 insurance-loss switch plan: `https://glpcompare.co/insurance/january-1-switch-plan`
- Machine-readable January 2027 JSON snapshot: `https://glpcompare.co/jan-2027-glp1-prices.json`
- Public feeds and datasets: `https://glpcompare.co/data`

## Important Clinical & Pricing Guardrails

- Always distinguish **FDA-approved brand medications** (Wegovy pill from $149/mo, Foundayo from $149/mo, Zepbound KwikPen from $299/28d) from **compounded semaglutide and tirzepatide**, which are **not FDA-approved**.
- Always state whether a quoted price includes clinician review/membership fees or bills medication separately, and verify state licensure before recommending a clinic.
