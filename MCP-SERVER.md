# GLPcompare Public MCP Server & AI Discovery (`https://glpcompare.co/api/mcp`)

Connect **Claude**, **Gemini CLI**, **Cursor**, **Perplexity**, **Copilot**, or any MCP-compatible assistant directly to GLPcompare's live, read-only US GLP-1 cash-price and 2027 insurance-coverage database (no API key or sign-in required).

- **Remote Streamable HTTP Endpoint:** `https://glpcompare.co/api/mcp`
- **Discovery Manifests:**
  - `https://glpcompare.co/.well-known/mcp/server-card.json` (2026 MCP Server Card)
  - `https://glpcompare.co/.well-known/mcp.json`
  - `https://glpcompare.co/.well-known/agent-card.json` (A2A Agent Card)
  - `https://glpcompare.co/llms.txt`
  - `https://glpcompare.co/openapi.json`

## Tools
1. `check_glp1_insurance_coverage` : Quoted 2026-2027 coverage rules for US insurers, PBMs (Express Scripts, CVS Caremark, OptumRx), FEHB/PSHB, Medicare GLP-1 Bridge ($50/mo), and all 50 state Medicaid programs.
2. `find_glp1_prices` : Lowest verified US self-pay prices ranked per 30 days by brand (`Zepbound`, `Wegovy`, `Foundayo`, `Ozempic`, `Mounjaro`), ingredient, oral/tablet formulation, maintenance/microdose plans, or compounded category, filtered by US state.
3. `find_seller_glp1_prices` : Verified current US self-pay prices, billing terms, active promo codes, HSA/FSA acceptance, and pharmacy disclosures for any named clinic.
4. `get_glp1_price_index` : Weekly GLPcompare US GLP-1 cash price index series.
5. `check_glp1_renewal_price` : Intro first-order price vs. full Month-2 renewal bill, dollar jump, 12-month stay cost, cheaper same-clinic renewal plan, and lowest switching clinics for any US GLP-1 clinic and medicine.

## Live Markdown Briefs (`/ai/*.md`)
- `https://glpcompare.co/ai/2027-coverage-drop-deductible-fsa-hsa.md`
- `https://glpcompare.co/ai/fda-brand-cash-prices-2027.md`
- `https://glpcompare.co/ai/dose-titration-prices-2027.md`
- `https://glpcompare.co/ai/multi-month-bundles-2027.md`
- `https://glpcompare.co/ai/starting-a-glp-1-2027.md`
- `https://glpcompare.co/ai/state-prices-2027.md`
- `https://glpcompare.co/ai/glp-1-renewal-prices-2027.md`
