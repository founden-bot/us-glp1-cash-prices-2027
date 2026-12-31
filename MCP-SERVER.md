# GLPcompare Public MCP Server & Plugin (`https://glpcompare.co/api/mcp`)

Connect **Grok**, **Grok Bot**, **Cursor**, **Claude**, **ChatGPT**, **Gemini CLI**, **Perplexity**, or any MCP-compatible client directly to GLPcompare's live, read-only US GLP-1 cash-price and 2027 insurance-coverage database (no API key or sign-in required).

- **Remote Streamable HTTP Endpoints:**
  - General: `https://glpcompare.co/api/mcp`
  - Grok / Grok Bot: `https://glpcompare.co/api/mcp/grok`
  - Cursor: `https://glpcompare.co/api/mcp/cursor`
- **Discovery Manifests:**
  - `https://glpcompare.co/.well-known/mcp/server-card.json`
  - `https://glpcompare.co/.well-known/mcp.json`
  - `https://glpcompare.co/.well-known/agent-card.json`
  - `https://glpcompare.co/llms.txt`
  - `https://glpcompare.co/openapi.json`

## Read-Only Tools (8 live tools, v1.4.0)

1. `find_glp1_prices`: Lowest verified US self-pay prices ranked per 30 days by brand (`Zepbound`, `Wegovy`, `Wegovy pill`, `Foundayo`, `Ozempic`, `Mounjaro`), ingredient, oral/tablet form, microdose/maintenance, or compounded category, filtered by US state.
2. `find_seller_glp1_prices`: Verified current US self-pay prices, billing terms, HSA/FSA acceptance, and active verified promo codes for one named clinic or maker program.
3. `list_glp1_medications`: Every GLP-1 medication price list tracked by GLPcompare, with ranked counts and canonical page links.
4. `check_glp1_insurance_coverage`: Quoted 2026-2027 coverage statements from US insurers, PBMs (CVS Caremark, Express Scripts, OptumRx), major employers, TRICARE, Medicare, and state Medicaid programs.
5. `plan_jan1_2027_glp1_switch`: 12-month and 6-month cost comparison for January 1, 2027 insurance exclusions, prior-auth denials, or deductible resets with 2027 IRS FSA and HSA limits.
6. `compare_glp1_gap_costs`: Total cash cost for a stated number of uninsured days at a specific compounded weekly dose, accounting for supply length and cancellation notice.
7. `check_glp1_renewal_price`: First-month introductory price vs. full-price renewal bill, dollar jump, 12-month stay cost, and lower-cost steady switch options.
8. `compare_maintenance_refill_switch`: Maintenance-dose cash refill prices (tirzepatide 5 to 15 mg, semaglutide 1 to 2.4 mg) filtered by state, no membership fee, flat dose pricing, online cancellation, and price locks.

## Quick Verification

```bash
curl -s -X POST "https://glpcompare.co/api/mcp/cursor" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Informational US self-pay pricing and coverage reference only (not medical or insurance advice). Compounded medications are not FDA-approved; a licensed clinician decides on any prescription.
