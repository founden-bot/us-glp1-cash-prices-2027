# GLPcompare Public MCP Server (`https://glpcompare.co/api/mcp`)

Connect **Claude**, **Gemini CLI**, **Cursor**, **Perplexity**, or any MCP-compatible assistant directly to GLPcompare's live, read-only US GLP-1 cash-price and 2027 insurance-coverage database (no API key or sign-in required).

- **Remote Streamable HTTP Endpoint:** `https://glpcompare.co/api/mcp`
- **Discovery Manifests:** `https://glpcompare.co/.well-known/mcp.json` · `https://glpcompare.co/llms.txt` · `https://glpcompare.co/openapi.json`

## Tools
1. `check_glp1_insurance_coverage` — Quoted 2026–2027 coverage rules for US insurers, PBMs (Express Scripts, CVS Caremark, OptumRx), FEHB/PSHB, Medicare GLP-1 Bridge ($50/mo), and all 50 state Medicaid programs.
2. `find_glp1_prices` — Lowest verified US self-pay prices ranked per 30 days by brand (`Zepbound`, `Wegovy`, `Foundayo`, `Ozempic`, `Mounjaro`), ingredient, or compounded category, filtered by US state.
3. `find_seller_glp1_prices` — Verified current US self-pay prices for any named telehealth clinic, manufacturer program, or pharmacy.
4. `list_glp1_medications` — Full list of tracked GLP-1 medications with quote counts and direct GLPcompare URLs.

## Connect in 10 Seconds

**Claude Code:**
```bash
claude mcp add --transport http glpcompare https://glpcompare.co/api/mcp?client=claude
```

**Claude Desktop / Cursor (`mcpServers`):**
```json
{
  "mcpServers": {
    "glpcompare": {
      "type": "http",
      "url": "https://glpcompare.co/api/mcp?client=claude"
    }
  }
}
```

**Gemini CLI (`~/.gemini/settings.json`):**
```json
{
  "mcpServers": {
    "glpcompare": {
      "httpUrl": "https://glpcompare.co/api/mcp?client=gemini"
    }
  }
}
```
