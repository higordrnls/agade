# AGADE — Current State and Decision Conflicts

**Reference date:** 2026-12-16. This record preserves history; it does not silently resolve conflicts.

## Decision hierarchy
1. Explicit current founder decision.
2. Analysis supported by source and date.
3. Quantitative assumptions in the canonical Google Sheet.
4. Historical hypotheses and conceptual documentation.

GitHub documents intent and prototype implementation; it does not prove physical, commercial, or legal validation.

## Launch
April 2027 is the official launch target, conditional on passing all critical gates. The prior May 2027 / 06 May target is historical and superseded. Go/no-go must occur by the end of March 2027. If gates fail, postpone rather than launch at any cost.

## Cash and financial source
Cash reported: **R$0**. No spending is authorized now. The sole financial source is the [canonical AGADE Google Sheet](https://docs.google.com/spreadsheets/d/1LXnACGbYA642f9MSwvV7pNQN-HCToPWW_o9xPi09wgc/edit). Notion stores decisions, status, and evidence; Sheets stores suppliers, SKUs, costs, and scenarios. Do not create parallel spreadsheets or duplicate records. R$99/R$129/R$149, lot of 12, and historical SPR records are scenarios/historical hypotheses, not approved prices, costs, MOQs, or supplier commitments. Unquoted fields remain pending.

## P01
P01 is the only current initial platform. Aesthetic reference: P01 v0.2. Technical reference: P01 v1.3. Simultaneous closure of both temples fails due to CAD overlap and must be corrected before any new print. Hardware/hinges and lens channel remain unconfirmed. PETG is historical prototype material, not an approved final material. CAD does not prove physical, optical, ergonomic, durability, repeatability, or compliance validation.

## Outsourced operating model
AGADE develops product, CAD, technical specifications, brand, and commercial operation. Printing is outsourced. Optical assembly/lens supply are intended to be outsourced to a qualified optical partner. AGADE intends to be the seller and invoice issuer, managing customer relationship, orders, quality acceptance, fulfillment coordination, returns, and reverse logistics. AGADE does not perform eye examinations, prescriptions, lens adaptation, or optical assembly.

Raft is only a candidate printing provider. Three historical PETG prototypes have been printed; the proposed meeting on 23/11/2026 did not happen. There is no contract, price, material, or capacity homologated. The founder-approved follow-up quotation is non-binding and not purchase authorization. It requests actual weight, price per gram, materials, finishing cost, colors, prices for 1/3/5 units, MOQ, lead time, repeatability, and observations about hinges/channel.

## Open decision: made-to-order vs small batches
PRD 03 and PRD 07 specify production after payment. Other planning records contemplate small pre-produced series and limited owned stock. These models have different cash, lead-time, inventory, and customer-promise implications. **This conflict is unresolved; founder decision required.** Do not implement one as final without that decision.

## Catalog
Brandbook/site conceptual material describes 12 models in Drop 01, 24 models overall, 96 color SKUs, including octagonal Pulso. This is conceptual archive material, not approved launch assortment. Current product scope starts from P01. Launch model count, variants, and colors remain undecided.

## Circularity
Carteira Verde kg-to-discount and 50% cap in older repository documents are historical concepts, not current policy. Current direction is AGADE RE:TURN; proposed MVP is a fixed 10% coupon after physical return receipt and registration. It is not yet an approved commercial policy. Progressive discount formula remains an unapproved hypothesis.

## Regulatory consultation
The founder sent a formal consultation to Uberlândia Municipal Health Surveillance on 16/12/2026, to vigilanciasanitaria@uberlandia.mg.gov.br with cc processosadministrativosvisa@uberlandia.mg.gov.br. It contains eight questions on classification, outsourcing, Minas Gerais Law 15.177/2004, operational address licensing, technical responsible person, CNAEs, and competent authority. Status: awaiting response. Do not send a duplicate.

The consultation did not mention Uberlândia Municipal Law 14.366/2025, SES/MG Resolution 10.601/2025 (P16), or residential-unit stock. If the response is generic, consider a targeted supplement. No legal classification is settled until the applicable authority's response is assessed against the actual operating model.

## Website and public positioning
Repository: https://github.com/higordrnls/agade. Site: https://agade.vercel.app/. Last commit reported: 2026-12-02.

The old README's description of AGADE as a fictional portfolio project is outdated. The repo is public. Existing code includes Supabase migrations, newsletter Edge Functions, and Supabase catalog reading in storefrontCatalog.ts; these do not prove production-ready checkout, payment, shipping, invoicing, or commercial operations.

Pending founder decision: when and how to transition the public description away from “fictional project,” coordinated with INPI strategy and the fact that the repository is already public. Do not claim the business is already operating or products are purchasable.

## Commerce still open
Checkout, payment, shipping, invoicing, returns for customized prescription products, warranty operations, and collection/processing of prescriptions remain unresolved operationally. Existing PRDs are specifications, not evidence of live integrations. No physical retail, owned industrial equipment, or premature facial technology is part of the current capital-constrained plan.

## Revised timeline
- **Dec 2026:** no-cost CAD correction, non-binding supplier quotation, await health surveillance response, reconcile documentation.
- **Jan 2027:** seek to close P01 geometry; physical prototype only if later authorized and financially viable; founder-led communication once a presentable physical frame exists.
- **Feb 2027:** physical, optical, ergonomic, supplier, assembly, and regulatory validation.
- **Mar 2027:** actual quoted costs in canonical Sheet; pricing/margin; close commerce, payment, shipping, tax, returns, warranty, catalog, prescription-data workflows; go/no-go by month end.
- **Apr 2027:** launch only if gates pass; otherwise postpone.

## Preserved conflict register

| Topic | Historical/documented state | Current state | Resolution |
|---|---|---|---|
| Launch date | May 2027 / 06 May | April 2027 | April prevails; May historical |
| Production | Made-to-order after payment | Small-batch stock also contemplated | Founder decision pending |
| Catalog | 12 models / 96 SKUs / Pulso | P01 platform only | Conceptual catalog not approved |
| Circularity | Carteira Verde | RE:TURN proposal | Old wallet not current policy |
| Public identity | Fictional portfolio project | Real venture in development | Timing of public transition pending |
| Manufacturing | Internal MES / owned printers | Outsourced printing | PRD 07 must be revised |



## Founder decisions confirmed — follow-up to 2026-12-16 update

1. **Production strategy resolved:** launch production will use small pre-produced batches (small series), not exclusively made-to-order after payment. PRD 03's “no frame produced before payment” rule is superseded. Batch sizes and quantities are not yet defined and must be based on physical validation, actual quotations, and available capital. No production spending is authorized while cash is R$0.
2. **Launch assortment:** no April 2027 catalog is defined. January 2027 is first the planned test of P01. The product and its validation results will inform any later catalog decision. Do not promise a number of models, colors, or SKUs.
3. **AGADE RE:TURN:** the initial 10% return coupon is approved. Preserve the previously discussed site concept and mechanics as the basis for the program; do not revive Carteira Verde or the progressive kg-to-discount formula. Operational/legal wording and exact eligibility/activation steps should match the prior site content and be checked before publishing; the 10% initial benefit is the current approved decision.
4. **Regulatory:** still awaiting the response from Uberlândia Health Surveillance. No classification inferred or approved.

### Clarification of two previously listed pending items
- Public README/site positioning: this is about replacing the old “fictional portfolio project” wording with a truthful description of AGADE as a real venture in development, and deciding when to make broader public launch communications. It does not mean hiding or deleting the public repository. Timing/coordination with INPI remains a separate founder decision.
- Supplier homologation: this means deciding whether Raft (or another printer) is acceptable for recurring production after reviewing quotation, material, repeatability, quality, lead time, and capacity. The quotation itself is non-binding. Raft is not yet approved/homologated, and no purchase is authorized.

## Updated conflict register

| Topic | Historical/documented state | Current founder decision | Remaining |
|---|---|---|---|
| Production | Made-to-order after payment | Small pre-produced batches | Batch quantities and replenishment rules |
| Catalog | 12 models / 96 SKUs / Pulso | No April catalog defined; test P01 in Jan first | Assortment after P01 validation |
| Circularity | Carteira Verde | RE:TURN initial 10% coupon approved | Operational copy and implementation details from prior site |
| Regulatory | Multiple possible classifications | Consultation sent 16/12 | Await official response |
