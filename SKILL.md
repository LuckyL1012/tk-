---
name: realtime-product-radar
description: Monitor cross-border ecommerce products, score multi-source growth signals, identify lifecycle and expansion opportunities, verify suppliers, and prepare fact-grounded listing packages for TikTok Shop or manual upload. Use for requests about product radar, SEA product discovery, underwear or pet-supply sourcing, supplier comparison, listing preparation, 30/60-minute monitoring, or turning trend data into compliant product packages.
---

# Realtime Product Radar

Use this skill to run a fact-first workflow from opportunity discovery to a reviewable listing package. The default scope is TikTok Shop-style cross-border commerce, Southeast Asia sites, and underwear/pet supplies.

## Operating rules

- Treat radar scores as decision support, never as a promise of GMV, traffic, profit, or listing approval.
- Separate confirmed facts, estimates, and recommendations in every output.
- Prefer connected specialist APIs or authorized exports first; then validated local providers; use browser/public search only as supplemental verification.
- Never bypass login, CAPTCHA, anti-bot controls, platform access controls, or commercial data restrictions.
- Keep every source URL, source name, observation time, currency, market, and confidence value.
- Do not auto-publish unless the user has explicitly authorized a supported platform connection and the platform workflow is available. Otherwise produce a manual-upload package and a publish checklist.
- For lingerie, avoid unsupported body-worn claims and sensitive presentation. Do not invent material, certification, sizing, shipping, inventory, or performance claims.

## Workflow

1. Define market, site, category, time window, minimum sample size, and output mode.
2. Collect or import product, sales/GMV, advertising, creative, creator, and engagement signals. Mark mock/imported/live provenance.
3. Normalize IDs, currency, timestamps, units, category, and site. Deduplicate by platform ID first; use title/image matching only with an explicit confidence score.
4. Calculate opportunity score, coverage, lifecycle, alerts, and 3/7-day expansion forecast. Show the evidence behind each result.
5. Select candidates with minimum coverage and exclude duplicates, unsupported brands, watermarks, restricted goods, and unverified claims.
6. Verify at least three eligible suppliers when available. Compare price, MOQ, variants, shipping, response/service signals, platform labels, supplier tenure, and source URL.
7. Build one package per candidate: source facts, supplier URLs, product card images, English title, five bullets, description, SKU/variant table, reference-only size chart if needed, and upload checklist.
8. Audit source links, claims, images, filenames, product folders, and publish status.

## Selection and scoring

Use the configurable default model: commercial 25%, growth 20%, advertising 20%, creative 15%, creator 10%, market fit 10%. Apply coverage correction and show raw score, adjusted score, missing signals, and model version.

Use lifecycle labels: new discovery, test, growth, expansion, mature, decline, or insufficient data. Treat expansion-ready as valid only when at least three independent signal groups rise together and the minimum sample-size rule passes.

## Listing and sourcing output

Unless another format is requested, output exactly one optimized English title and five concise English bullets per product. Keep facts sourced from supplier/platform records. Put measurements, composition, certifications, shipping, inventory, and return terms that are not verified into `needs_confirmation`.

Use [references/listing-package.md](references/listing-package.md) for package structure and [references/provider-contract.md](references/provider-contract.md) for new data adapters.

## Automation cadence

Offer 30-minute and 1-hour refresh modes. Record last successful run, source health, latency, coverage, and errors. If a provider is stale, generate a data-stale warning instead of interpreting missing data as product decline. Preserve snapshots between runs.

## Platform and sub-store boundary

“Sub-store” is not a universal platform permission. Verify account role, shop ownership, regional availability, API scopes, and publishing permissions. If unavailable, do not claim synchronized publishing; deliver a ready-to-upload package and a manual confirmation step.

## Bundled references

- [listing-package.md](references/listing-package.md): product facts, supplier comparison, media, copy, SKU, and audit format.
- [provider-contract.md](references/provider-contract.md): adapter contract and real-data integration checklist.
