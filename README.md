# Property Buy / No-Buy

A reusable AI research skill for decision-grade residential property due diligence.

It is designed to answer:

> **Given what we know today, should I buy this property, under what conditions, and at what price?**

The skill goes beyond listing summaries. It verifies property identity and ownership structure, researches current public records, analyzes value and comparable sales, examines association and structural risk, models carrying costs, stress-tests adverse scenarios, and produces a clear **BUY / BUY WITH CONDITIONS / NO BUY / INSUFFICIENT INFORMATION** recommendation.

## Best suited for

- Condominiums
- Cooperatives
- HOA properties
- Older multi-family buildings
- Coastal and hurricane-exposed properties
- Foreclosures and REO listings
- Cash-only listings
- Properties with possible special assessments
- Buildings with financing, insurance, reserve, or structural concerns

## What the skill analyzes

- Legal property identity and ownership type
- Current listing and transaction status
- Same-building and nearby comparable sales
- Fair-value range and price-per-square-foot analysis
- Opening offer, target price, maximum price, and walk-away price
- HOA / condo / co-op budget, reserves, assessments, and capital work
- Structural inspection and reserve requirements
- Flood, hurricane, storm-surge, and coastal exposure
- Master insurance and unit-owner insurance risk
- Property taxes and expected post-purchase carrying cost
- Financing eligibility and resale liquidity
- Litigation, permits, code issues, and title-related warning signs
- Rental, pet, parking, transfer, and board restrictions
- Unit-specific issues such as floor, view, privacy, noise, and water exposure
- Five-year ownership scenarios
- Stress tests for fee increases, assessments, value declines, and early resale
- Missing due-diligence documents
- Questions for the seller, association, inspector, insurer, and lender

## Core safeguard

The skill verifies the **legal ownership structure before valuation**.

A property marketed online as a "condo" may legally be a cooperative, land-lease interest, or another structure. That distinction can materially change financing, statutory protections, assessments, title rights, rental rules, and resale liquidity.

The skill distinguishes:

- **VERIFIED FACT**
- **CALCULATED ESTIMATE**
- **REASONABLE INFERENCE**
- **UNVERIFIED CLAIM**
- **MISSING INFORMATION**
- **CONFLICTING INFORMATION**

Critical missing evidence is not treated as good news by default.

## Files

| File | Purpose |
|---|---|
| [`SKILL.md`](SKILL.md) | Complete reusable AI skill instructions |
| [`PROPERTY_INPUT_TEMPLATE.md`](PROPERTY_INPUT_TEMPLATE.md) | Optional structured input form |
| [`EXAMPLE.md`](EXAMPLE.md) | Example invocation |
| [`LICENSE`](LICENSE) | MIT license |

## Quick start

At minimum, provide the property address and unit number when applicable.

```text
Use the Property Buy / No-Buy skill to analyze:
2076 S Ocean Drive, Unit 207, Hallandale Beach, Florida.

I am considering a cash purchase as a second home.
Research current information and give me a Buy / No-Buy recommendation,
fair-value range, target price, maximum price, and walk-away price.
```

You can also copy and complete [`PROPERTY_INPUT_TEMPLATE.md`](PROPERTY_INPUT_TEMPLATE.md) when you want the analysis to reflect your budget, intended use, financing plan, ownership period, or deal-breakers.

## Expected output

The final report covers property identity, transaction status, valuation and comparables, association finances, structural and statutory risk, flood and insurance exposure, taxes, carrying costs, financing and resale liquidity, legal and permit issues, unit-specific risk, five-year scenarios, stress tests, red flags, missing documents, and final purchase conditions.

## Research standard

The workflow prefers primary and authoritative sources such as county property appraisers, county clerks, municipal building departments, state condominium/cooperative regulators, statutes, FEMA, court records, permits, and association records.

MLS-derived sites and real-estate portals may be used for market data, but they should not override official records when the two conflict.

## Important limitation

This project is a research and decision-support workflow. It is not legal, engineering, insurance, lending, tax, or appraisal advice and does not replace review by qualified professionals.

For a real purchase, material findings should be confirmed with the appropriate professionals and original documents before contractual deadlines expire.

## License

MIT. See [`LICENSE`](LICENSE).
