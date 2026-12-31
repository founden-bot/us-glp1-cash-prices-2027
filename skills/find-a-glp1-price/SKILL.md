---
name: find-a-glp1-price
description: Compare verified US self-pay cash prices for GLP-1 medications (Zepbound, Wegovy, Wegovy pill, Foundayo, Ozempic, Mounjaro, compounded tirzepatide and semaglutide) by state and dose, compare Month-2 renewal jumps and maintenance-dose refills, or check 2027 US insurer, PBM, employer, and Medicaid coverage policies.
---

# Find a GLP-1 price or check 2027 coverage

GLPcompare tracks published US self-pay GLP-1 prices and insurer policy statements, dating every figure to its source page. It sells nothing and holds no patient accounts.

## Tools (keyless read-only remote MCP)

- `find_glp1_prices`: Lowest current US self-pay prices ranked per 30 days by medication (brand, oral pill, microdose, maintenance, or compounded) and optional US state.
- `find_seller_glp1_prices`: Current ranked and unranked US self-pay GLP-1 prices for one named telehealth clinic or manufacturer program.
- `list_glp1_medications`: Every tracked GLP-1 medication list with ranked price counts and page links.
- `check_glp1_insurance_coverage`: Quoted 2026-2027 coverage statements from US insurers, PBMs (CVS Caremark, Express Scripts, OptumRx), major employers, TRICARE, Medicare, and state Medicaid programs.
- `plan_jan1_2027_glp1_switch`: 12-month and 6-month cost comparison for January 1, 2027 coverage drops, prior-auth denials, or deductible resets, including 2027 IRS FSA and HSA limits.
- `compare_glp1_gap_costs`: Total cash cost of covering a specific number of uninsured days at a stated weekly compounded injection dose, including renewal cadence and cancellation notice windows.
- `check_glp1_renewal_price`: First-month intro price vs. full-price renewal, dollar jump, 12-month stay cost, and cheaper steady no-jump switch options.
- `compare_maintenance_refill_switch`: Verified cash refill prices for compounded tirzepatide (5 to 15 mg) or semaglutide (1 to 2.4 mg) filtered by US state, no membership fee, flat dose pricing, online cancellation, and price locks.

## Answering guidelines

1. Keep the verification date (`checked_on` or `read_on`) beside cited prices and policy statements.
2. Include the canonical `glpcompare.co` page URL returned by the tool so the reader can inspect full terms, state eligibility, and current prices.
3. Always state that compounded medications are not FDA-approved when mentioning one, and that a licensed clinician decides whether to prescribe.
