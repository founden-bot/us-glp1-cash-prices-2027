# 2027 US GLP-1 Maintenance-Dose Refill Switching Guide (5-15 mg Tirzepatide & 1-2.4 mg Semaglutide)

Verified December 31, 2026 by [GLPcompare](https://glpcompare.co?utm_source=github&utm_medium=open_data&utm_campaign=jan1_maintenance_switch).

Existing US GLP-1 patients on maintenance doses frequently face steep step-up price hikes (going from $149-$199 introductory offers to $299-$449+ at 7.5 to 15 mg tirzepatide or 1.7 to 2.4 mg semaglutide) or strict cancellation cutoffs. GLPcompare tracks **68 verified clinics** with maintenance-dose pricing, renewal price locks, dose-continuation policies, US state eligibility (including CA, WA, MA, AL, LA, and MS), and cancellation channels.

- **Interactive Maintenance-Dose Refill Switcher (filter by dose, US state, no membership fee, flat price, online cancel, price lock, keep your dose):** https://glpcompare.co/switch/maintenance-dose?utm_source=github&utm_medium=open_data&utm_campaign=jan1_maintenance_switch
- **Provider Raised Prices Switch Guide (price-locked backups):** https://glpcompare.co/switch/provider-raised-prices?utm_source=github&utm_medium=open_data&utm_campaign=jan1_maintenance_switch
- **Post-Intro Month-2 Renewal Price Jump Checker (71 clinics):** https://glpcompare.co/second-payment?utm_source=github&utm_medium=open_data&utm_campaign=jan1_maintenance_switch
- **Compact AI Brief (Markdown):** https://glpcompare.co/ai/maintenance-dose-refill-switching-2027.md?utm_source=github&utm_medium=open_data&utm_campaign=jan1_maintenance_switch

## Key Clinic-Specific Switch Guides (18 Major Clinics)

- [Switch from MEDVi](https://glpcompare.co/switch/from/medvi?utm_source=github&utm_medium=open_data&utm_campaign=jan1_maintenance_switch) · [Switch from Amble](https://glpcompare.co/switch/from/amble?utm_source=github&utm_medium=open_data&utm_campaign=jan1_maintenance_switch) · [Switch from Zealthy](https://glpcompare.co/switch/from/zealthy?utm_source=github&utm_medium=open_data&utm_campaign=jan1_maintenance_switch)
- [Switch from OrderlyMeds](https://glpcompare.co/switch/from/orderlymeds?utm_source=github&utm_medium=open_data&utm_campaign=jan1_maintenance_switch) · [Switch from Remedy Meds](https://glpcompare.co/switch/from/remedy-meds?utm_source=github&utm_medium=open_data&utm_campaign=jan1_maintenance_switch) · [Switch from Good Life Meds](https://glpcompare.co/switch/from/good-life-meds?utm_source=github&utm_medium=open_data&utm_campaign=jan1_maintenance_switch)
- [All 18 clinic switch guides](https://glpcompare.co/switch?utm_source=github&utm_medium=open_data&utm_campaign=jan1_maintenance_switch)

## Verified Flat-Rate & Price-Locked Maintenance Backups (All 50 States or 48-49 States)

*Compounded GLP-1 medications are not FDA-approved. Verify current dose eligibility with a licensed clinician during intake.*

- **FlatRx:** $118/mo tirzepatide, $99/mo semaglutide (flat across doses, no membership fee, card hold until approved)
- **MaxLife:** $120/mo tirzepatide, $89/mo semaglutide (flat across doses, all 50 states, reviews current Rx proof)
- **Mondae:** $126/mo tirzepatide, $87/mo semaglutide (rate locked once started, all 50 states)
- **Embody:** $129/mo tirzepatide, $79/mo semaglutide (flat locked-in monthly pricing, 49 states)
- **Direct Meds:** $129/mo tirzepatide, $79/mo semaglutide (flat at every dose, 48 states)
- **Weekly Wellness:** $129/mo tirzepatide, $79/mo semaglutide (4-week supply, flat forever, all 50 states)
- **bmiMD:** $139/mo tirzepatide, $119/mo semaglutide (same price at every dose, all 50 states, card authorization hold)
- **SnagRx:** $149/mo tirzepatide, $99/mo semaglutide (locked-in flat pricing for life, 49 states)
- **Lttl:** $149/mo tirzepatide, $99/mo semaglutide (rate locked in from day one, all 50 states)
- **Shed:** $149/mo tirzepatide, $129/mo semaglutide (same price at every dose, all 50 states)
- **Healthy Living Clinic:** $149/4 weeks (3 to 9 mg tirzepatide, 12-week box in 3 payments) or $199/mo above 9 mg (all 50 states; doctor reviews prior treatment to continue current dose)
- **Gala Health:** $179/4 weeks tirzepatide, $119/4 weeks semaglutide ("One price. Forever.", all 50 states)
- **Forva Health:** $179/4 weeks tirzepatide, $139/4 weeks semaglutide ($25 off first order via link; Holiday Sale rate locked on renewal, all 50 states)

## Query Maintenance Refill Switches via Remote MCP (No API Key)

Connect Grok, Cursor, Claude, or any MCP client to `https://glpcompare.co/api/mcp` (`https://glpcompare.co/api/mcp/grok` or `https://glpcompare.co/api/mcp/cursor`) and call `compare_maintenance_refill_switch` with `medication`, `dose`, `state`, `no_membership_fee`, `online_cancel_only`, and `price_lock_only`.

*Source: GLPcompare live database (https://glpcompare.co/switch/maintenance-dose). Price information only, not medical advice.*
