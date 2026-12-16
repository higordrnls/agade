# AGADE

https://agade.vercel.app/

> **Independent Brazilian eyewear brand in development — commercial launch targeted for April 2027, subject to validation gates.**

AGADE is an author-led eyewear project combining original product design, digital product development, outsourced digital manufacturing, optical-lab partnerships, and a future circularity program.

AGADE develops frame concepts, CAD, technical specifications, portfolio, brand, and customer experience. Physical 3D printing is outsourced; optical assembly and lens supply are intended to be performed by qualified third-party optical partners. AGADE intends to be the seller to the consumer, issue the invoice, and manage the commercial relationship, orders, customer service, fulfillment coordination, returns, and reverse logistics.

The project is not yet commercially operational. No product should be interpreted as available for purchase unless explicitly published as available through an operational sales channel. Renders, conceptual catalog entries, prices, SKUs, and scenarios in historical documentation are not evidence of validated products, real inventory, approved prices, or supplier commitments.

## Project status — 16 December 2026

- **Target launch:** April 2027, conditional on product, operational, legal, and financial gates.
- **Go/no-go:** by the end of March 2027.
- **Initial product platform:** P01. Approved aesthetic reference: P01 v0.2; latest technical reference: P01 v1.3.
- **Product status:** not physically validated or approved for sale.
- **Manufacturing:** outsourced. Raft is only a candidate printing provider; no contract, price, material, or capacity has been approved.
- **Optical assembly:** intended to be outsourced to a qualified optical partner.
- **Cash available (reported 16/12/2026):** R$0. No spending is currently authorized.
- **Regulatory status:** formal consultation sent to Uberlândia Municipal Health Surveillance on 16/12/2026; awaiting response.
- **Commercial operations:** checkout, payment, shipping, invoicing, returns, warranty workflow, and prescription-data handling are not yet operationally closed.

April 2027 is a target, not a commitment to launch regardless of readiness. If a critical gate is not met, launch must be postponed.

## Product and design

P01 is the only currently defined initial product platform. The P01 v0.2 visual reference must be preserved; P01 v1.3 is the current technical reference. The CAD still has a known collision/overlap when both temples are folded simultaneously. This must be corrected before any new print is authorized. Hardware, hinge interfaces, lens groove/channel, fit, durability, optical retention, and repeatability remain unvalidated.

Historical brandbook concepts for 12 models, 24 models across two Drops, 96 SKUs, and the octagonal Pulso frame are conceptual archive material. They are not an approved launch catalog. The launch assortment and number of variants remain undecided.

## Operating model

AGADE develops the product and CAD direction. Printing and optical assembly are outsourced. AGADE does not perform eye examinations, issue prescriptions, adapt lenses, or carry out optical assembly itself.

The commercial model remains undecided in one respect: older PRDs specify made-to-order production after payment, while other planning records contemplate small pre-produced batches and limited owned inventory. This conflict must be decided before customer-facing lead times, inventory rules, and checkout behavior are finalized.

No owned industrial printing equipment or physical retail store is part of the current capital-constrained plan.

## Circularity

AGADE RE:TURN is the current proposed direction for a voluntary take-back program. Its MVP proposal is a fixed 10% coupon after physical receipt and registration of a returned frame; this is not yet an approved commercial policy. The former Carteira Verde kg-to-discount mechanism and 50% cap are historical concepts, not current policy.

## Digital platform

The current frontend prototype uses React, TypeScript, Vite, and Tailwind CSS. The repository includes Supabase migrations, newsletter Edge Functions, and a Supabase catalog-reading implementation (storefrontCatalog.ts). These artifacts represent partial implementation, not a production-ready commerce backend.

Do not describe Supabase, database work, or all backend integration as entirely nonexistent. Conversely, do not claim checkout, Mercado Pago payments, shipping, invoicing, production orchestration, or commercial operations are live without separate verification.

## Finance and evidence

The canonical financial source is the [AGADE Google Sheet](https://docs.google.com/spreadsheets/d/1LXnACGbYA642f9MSwvV7pNQN-HCToPWW_o9xPi09wgc/edit).

Notion stores decisions, status, and evidence. The Google Sheet stores suppliers, SKUs, costs, and scenarios. Do not create parallel financial spreadsheets or duplicate supplier/cost records. Historical price scenarios (R$99/R$129/R$149), lot size 12, and SPR records are hypotheses or historical evidence, not approved prices, costs, or supplier commitments. Unquoted fields remain pending; never disguise estimates as quotations.

## Documentation and governance

- docs/brandbook/: brand and conceptual design history.
- docs/prd/: product requirements and intended platform behavior; some documents contain superseded assumptions and must be read alongside the dated decision record.
- docs/adr/: architecture decisions.
- prototype/: frontend prototype.
- supabase/: database migrations and Edge Functions.

The dated current-state record is [AGADE — Current State and Decision Conflicts, 2026-12-16](docs/decisions/2026-12-16-current-state-and-conflicts.md). It preserves conflicts instead of silently resolving them.

## Historical status note

This repository was originally presented as a fictional portfolio/concept project. That description is now outdated because AGADE is being developed as a real commercial venture. The repository is already public. The timing and manner of the public-facing transition, including coordination with the INPI trademark strategy, remain a pending founder decision. This README describes development status accurately without claiming that the business is already operating or that products are available.

## Technology

**Current prototype:** React, TypeScript, Vite, Tailwind CSS, Motion, React Router.

**Existing backend-related artifacts:** Supabase migrations, newsletter Edge Functions, Supabase catalog read path.

**Not yet confirmed operational:** production-grade authentication/access controls, Mercado Pago checkout/webhooks, shipping integrations, invoicing/tax workflow, order and outsourced-production coordination, returns, warranty, and customer-support workflows.



## Founder decisions confirmed — 16 December 2026

- **Production strategy:** small pre-produced batches (small series), not exclusively made-to-order after payment. Batch quantities and replenishment rules are not defined; they depend on P01 validation, supplier quotations, and available capital. No production spending is authorized while reported cash is R$0.
- **April catalog:** not defined. January 2027 is first the planned P01 test; the assortment will be considered after its results. Do not infer a number of models, colors, or SKUs from conceptual brandbook material.
- **AGADE RE:TURN:** the initial 10% return coupon is approved. The prior site concept and previously discussed mechanics remain the basis; Carteira Verde and kg-to-discount are not current policy.
- **Regulatory:** the formal consultation remains awaiting response.
