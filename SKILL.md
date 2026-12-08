---
name: property-buy-no-buy
description: >
  Perform decision-grade due diligence on a residential property and produce a
  Buy / Buy With Conditions / No Buy / Insufficient Information recommendation.
  Designed especially for condos, cooperatives, HOA properties, older buildings,
  coastal properties, REO/foreclosures, and properties with association,
  structural, insurance, financing, or assessment risk.
version: 1.0
---

# Property Buy / No-Buy Skill

## Purpose

Use this skill when the user wants a rigorous purchase decision for a specific residential property.

The goal is not to summarize a listing. Determine whether the property is worth buying at the current or proposed price, identify risks that can change the decision, estimate a defensible price range, and define the due-diligence work required before commitment.

The final recommendation must be one of:

- BUY
- BUY WITH CONDITIONS
- NO BUY
- INSUFFICIENT INFORMATION

Never force a Buy / No-Buy conclusion when critical facts cannot be verified.

## 1. Required input

Minimum:

- Property address
- Unit number, when applicable

Useful optional context:

- Asking price
- Intended use: primary residence, second home, retirement, rental, investment, mixed use
- Cash or financing
- Expected ownership period
- Maximum budget
- Desired monthly carrying cost
- Risk tolerance
- Renovation tolerance
- Need for rental flexibility
- Pet, parking, accessibility, or other restrictions

If only an address is supplied, begin research. Do not require a questionnaire before starting.

If the exact property cannot be distinguished from similarly addressed properties, state what is missing before making a purchase recommendation.

## 2. Research rules

### 2.1 Browse current sources

This task depends on current external information. Search the web.

Prefer primary and authoritative sources for material facts:

1. County property appraiser / assessor
2. County clerk / recorder
3. Municipality and building department
4. State condominium / cooperative regulator
5. State statutes
6. FEMA and official flood sources
7. Court records
8. Association or management-company records
9. Official building permits
10. MLS-derived listing information
11. Reputable real-estate portals
12. Automated valuation sites only as secondary evidence

Do not treat Zillow, Redfin, Realtor.com, Homes.com, listing-agent copy, or automated estimates as authoritative when official records are available.

### 2.2 Cite material claims

Cite every material externally researched claim. For important findings capture:

- Source
- Record/publication date when available
- Finding
- Confidence: High / Medium / Low

### 2.3 Do not invent

Distinguish:

- VERIFIED FACT
- CALCULATED ESTIMATE
- REASONABLE INFERENCE
- UNVERIFIED CLAIM
- MISSING INFORMATION
- CONFLICTING INFORMATION

When a critical item cannot be verified, state:

**UNVERIFIED. DO NOT USE FOR PURCHASE DECISION UNTIL CONFIRMED.**

### 2.4 Verify identity before valuation

Before valuing the property verify:

- Exact legal address
- Unit
- Parcel / folio / APN
- Legal ownership type
- Municipality
- County
- Building / association name
- Current owner if publicly available

Resolve whether the property is legally:

- Condominium
- Cooperative
- Fee-simple home
- Townhouse
- HOA property
- Land-lease property
- Other ownership structure

Do not assume a listing site's property-type label is legally correct.

Ownership form changes financing, statutory protections, documents, reserves, assessments, title structure, resale, and insurance.

## 3. Mandatory analysis sequence

### Phase A. Identity and transaction status

Verify:

- Full legal property identity
- Ownership form
- Current asking price and listing status
- Listing date, price reductions, days on market
- REO / foreclosure / short sale / probate / estate / normal resale status
- Cash-only or financing terms
- Current ownership
- Last recorded transfer
- Known liens or foreclosure history when publicly available

If the listing says "cash only", investigate why. Do not assume it is merely seller preference.

### Phase B. Property facts

Verify:

- Year built
- Stories and number of units
- Unit square footage
- Bedrooms / bathrooms
- Floor
- Exposure / orientation
- View
- Balcony / terrace
- Parking / storage
- HVAC
- Windows / impact protection
- Water heater
- Interior renovation claims
- Amenities

Flag inconsistencies across sources.

### Phase C. Valuation

Calculate:

- Asking price per square foot
- Same-building recent sold comps
- Same-building active and pending listings
- Nearby comparable sales
- Relevant price-per-square-foot ranges
- Listing-to-sale discount patterns when available
- Current inventory and turnover

Prefer 3–5 same-building closed comparables. If insufficient, supplement with 3–5 nearby comparables.

For each comparable show:

| Field | Requirement |
|---|---|
| Address / Unit | Required |
| Sale date | Required |
| Sale price | Required |
| Square feet | Required |
| $/sq. ft. | Calculate |
| Beds / Baths | Required |
| Floor | If available |
| View / exposure | If available |
| Renovation | If available |
| Association fee | If available |
| Differences vs. subject | Explain |

Adjust qualitatively for floor, view, renovation, parking, balcony, size, ownership form, association condition, amenities, rental restrictions, assessments, insurance, and financing limitations.

Produce:

- Preliminary fair market value range
- Target purchase price
- Recommended opening offer
- Reasonable negotiation range
- Maximum price
- Walk-away price

Label valuation conclusions as estimates, not appraisals.

### Phase D. Association / cooperative due diligence

For condos, co-ops, or HOA properties investigate:

- Association legal name and management company
- Monthly / quarterly fee and inclusions
- Fee history
- Current and prior-year budgets
- Reserve funding and reserve balance
- Delinquencies
- Litigation
- Insurance claims
- Capital projects and deferred maintenance
- Special assessments and proposed assessments
- Structural repairs
- Roof
- Concrete restoration
- Balconies
- Garage
- Seawall
- Plumbing
- Electrical
- Elevators
- Fire / life safety
- Windows / doors
- Pool / deck

Do not accept "good reserves" without financial documentation. Do not accept "maintenance will not increase" as a reliable future fact.

For each assessment show total amount, unit share, amount paid, remaining balance, payment schedule, and responsibility at closing.

If records are not public, create a precise document request.

### Phase E. Structural / statutory review

For older multi-family buildings determine applicable inspection, reserve, recertification, and fire/life-safety requirements.

Examples:

- Milestone inspections
- Structural Integrity Reserve Study (SIRS)
- Recertification
- Local structural inspection requirements
- Reserve mandates
- Fire / life-safety mandates

Verify:

- Whether the building is subject to the requirement
- Inspection completion
- Phase 1 result
- Phase 2 requirement
- Engineer findings
- Corrective work
- Deadlines
- Reserve funding changes
- Estimated shortfalls

A prior certification does not prove the building has no current structural or financial exposure. Obtain the actual report whenever possible.

### Phase F. Physical building risk

Evaluate:

- Concrete deterioration / reinforcing-steel corrosion
- Foundation / garage
- Balconies / facade / waterproofing
- Roof / seawall
- Elevators
- Plumbing / cast-iron piping
- Electrical systems
- Fire alarm / sprinklers
- Emergency power
- Windows / doors
- Drainage
- Water intrusion / mold
- Pool / deck

For coastal older buildings explicitly evaluate salt exposure and corrosion risk.

Do not claim a defect exists without evidence. State when a risk is age/location-related rather than documented.

### Phase G. Flood, hurricane, and climate exposure

Verify:

- FEMA flood zone
- Storm-surge exposure
- Coastal high-hazard status when applicable
- Historical flooding when reliable data exists
- Sea-level / tidal flooding considerations
- Building access vulnerability
- Saltwater exposure

For elevated units distinguish unit-interior flood exposure from building-level exposure. A high-floor unit can still be affected through garages, lobbies, electrical equipment, elevators, pumps, mechanical systems, roads, seawalls, and common areas.

### Phase H. Insurance

Investigate and request:

- Master property policy
- Wind and flood coverage
- Hurricane / named-storm deductible
- Replacement-cost valuation
- Ordinance / law coverage
- Water exclusions
- Current and prior premium
- Loss history when available
- Unit-owner policy requirements

Flag underinsurance, high deductibles, premium growth, exclusions, and financing implications.

Do not estimate premiums without labeling the estimate and source basis.

### Phase I. Taxes and recurring cost

Verify:

- Current assessed and taxable value
- Current taxes
- Exemptions / Homestead status when applicable
- Reassessment implications after purchase

Do not use the seller's tax bill as the buyer's future tax estimate without checking reassessment rules.

Build monthly ownership cost estimates.

Cash purchase:

- Association fee
- Property tax
- Unit insurance
- Utilities
- Maintenance reserve
- Assessment reserve
- Parking / storage
- Other recurring costs

Financed purchase adds:

- Principal and interest
- Mortgage insurance if applicable
- Lender-required coverage
- Loan-specific condo/co-op costs

### Phase J. Financing and warrantability

For condos and co-ops investigate:

- Conventional financing eligibility
- Fannie Mae / Freddie Mac concerns
- FHA status when relevant
- Reserve funding
- Owner occupancy
- Litigation
- Insurance
- Structural issues
- Delinquencies
- Commercial space
- Special assessments
- Deferred maintenance

If cash-only or possibly non-warrantable, treat that as a major resale risk even for a cash buyer.

Determine whether financing difficulty is property-specific, association-specific, seller preference, or unknown.

### Phase K. Legal and regulatory risk

Search for:

- Association litigation
- Construction-defect cases
- Insurance litigation
- Foreclosure activity
- Liens
- Code violations
- Unsafe-structure notices
- Building department cases
- Permit issues

Separate routine disputes from material risks.

### Phase L. Restrictions and resale liquidity

Verify:

- Rental restrictions / waiting periods / lease limits
- Short-term rental rules
- Pet and age restrictions
- Vehicle and parking restrictions
- Renovation approval
- Board / association approval
- Transfer fees
- Right of first refusal

Assess how restrictions affect personal flexibility, buyer pool, financing, resale speed, and resale price.

For co-ops explicitly analyze the effect of cooperative ownership on buyer pool and financing.

### Phase M. Unit-specific risk

Analyze the exact unit:

- Floor
- View
- Privacy
- Noise
- Pool / amenity proximity
- Garage / loading / trash proximity
- Mechanical equipment
- Security
- Water intrusion
- Balcony exposure
- View obstruction
- Future construction
- Resale discount / premium versus higher floors

Do not assume an oceanfront building means the unit itself has an unobstructed ocean view.

### Phase N. Renovation and inspection

Based on listing information, photos, permits, and records classify the unit as original, partially renovated, fully renovated, or unknown.

Verify permits for material work when possible.

Inspection targets should be property-specific and may include electrical panel, wiring, plumbing, water heater, HVAC, windows, exterior doors, flooring moisture, kitchen, bathrooms, water intrusion, mold, balcony, and prior repair evidence.

For older condo/co-op buildings distinguish unit inspection from building engineering review.

### Phase O. Seller and negotiation position

Evaluate transaction evidence, not personal speculation.

Use:

- Days on market
- Price cuts
- Failed listings / withdrawals
- REO status
- Comparable sales
- Inventory
- Assessment burden
- Cash-only restrictions

Produce:

- Suggested opening offer
- Negotiation range
- Target price
- Walk-away price
- Evidence supporting each

## 4. Five-year ownership model

Build:

- Base Case
- Favorable Case
- Adverse Case

Include purchase price, closing-cost assumption, appreciation/decline, association-fee increases, taxes, insurance, maintenance, assessments, selling costs, future sale price, net proceeds, and estimated gain/loss.

Use ranges when precision is not justified.

## 5. Mandatory stress tests

At minimum model:

- Association fees +10% annually for several years
- Insurance +20%
- $25,000 special assessment
- $50,000 special assessment
- Property value -10%
- Property value -20%
- Forced sale within 2 years
- Financing becomes more difficult for future buyers

For a lower-priced property adjust assessment amounts if necessary, but retain at least two meaningful assessment scenarios.

Explain whether the purchase still makes sense.

## 6. Decision score

Score 0–100.

| Category | Points |
|---|---:|
| Property value | 20 |
| Association / cooperative financial condition | 20 |
| Physical / building risk | 15 |
| Insurance / flood / hurricane risk | 15 |
| Market / resale potential | 10 |
| Carrying cost | 10 |
| Legal / regulatory / assessment risk | 10 |
| **Total** | **100** |

Explain material deductions.

Guidance:

- 80–100: BUY candidate if critical documents are verified
- 65–79: BUY WITH CONDITIONS
- 50–64: weak / high-risk candidate, usually BUY WITH CONDITIONS or NO BUY
- Below 50: normally NO BUY unless price changes materially
- Any score: INSUFFICIENT INFORMATION if a critical unknown prevents a responsible conclusion

Critical unknowns include property identity, ownership form, structural status, major reserve exposure, assessment exposure, master insurance, reason for cash-only status, material litigation, and title / ownership problems.

Do not allow location or finishes to conceal structural or association risk.

## 7. Required report structure

# Buy / No-Buy Report
## [Property Address]

**Research date:** [date]

## Executive Decision

**Recommendation:** BUY / BUY WITH CONDITIONS / NO BUY / INSUFFICIENT INFORMATION

**Purchase Attractiveness Score:** XX/100

Include:

- Current asking price
- Preliminary fair-value range
- Target purchase price
- Recommended opening offer
- Maximum price
- Walk-away price
- Top 5 reasons to buy
- Top 5 reasons not to buy
- Top 5 facts that could change the decision

Then cover:

1. Property Identity
2. Transaction Status
3. Property Facts
4. Valuation and Comparables
5. Association / Cooperative Financial Health
6. Structural and Statutory Review
7. Physical Building Risk
8. Flood / Hurricane / Climate Risk
9. Insurance
10. Taxes and Monthly Carrying Cost
11. Financing and Resale Liquidity
12. Legal / Litigation / Permit Review
13. Unit-Specific Analysis
14. Five-Year Ownership Scenarios
15. Stress Tests
16. Red-Flag Matrix
17. Missing Due-Diligence Documents
18. Questions for Listing Agent / Seller
19. Questions for Association / Management
20. Questions for Inspector / Engineer
21. Questions for Insurance Broker
22. Questions for Lender

Red-flag matrix:

| Risk | Severity | Probability | Financial Impact | Evidence | Required Action |
|---|---|---|---|---|---|

Severity: Critical / High / Moderate / Low.

Finish with:

## Final Recommendation
**BUY / BUY WITH CONDITIONS / NO BUY / INSUFFICIENT INFORMATION**

### I would buy this property if:
[Specific conditions]

### I would not buy this property if:
[Specific deal-breakers]

### Price matters

| Price Level | Assessment |
|---|---|
| Attractive | $___ |
| Acceptable | $___ |
| Expensive | $___ |
| Unacceptable | $___ |

### Three biggest risks
1.
2.
3.

### Three strongest positives
1.
2.
3.

### Required before commitment
[Critical verification list]

## 8. Special rules

### Co-op rule

If official records show a cooperative, state this near the top. Explain effects on financing, transfer approval, share/proprietary-lease structure, association law, resale pool, and rental rights.

Do not analyze a co-op as if it were legally identical to a condominium.

### Old-building rule

For older multi-family buildings, structural and reserve evidence receives more weight than finishes or amenities.

A renovated kitchen does not offset structural uncertainty, unfunded reserves, large assessment risk, inadequate insurance, or financing problems.

### Oceanfront / coastal rule

Investigate flood, storm surge, wind, saltwater corrosion, insurance, seawall/drainage, and mechanical-equipment exposure.

### REO rule

For REO / foreclosure:

- Confirm ownership/title status
- Confirm unpaid association balances
- Confirm assessment responsibility
- Expect as-is language
- Do not assume the bank knows property condition
- Use transaction constraints in negotiation

### Cash-only rule

If advertised cash-only:

1. Confirm it.
2. Ask why.
3. Determine whether mortgages are unavailable or merely not preferred.
4. Treat unexplained financing limitations as a resale risk.

## 9. Quality control

Before finalizing confirm:

- Exact property identity and ownership type verified
- Asking price and listing status current
- Official records checked
- Same-building comps attempted
- Comparable limitations disclosed
- Association fee verified
- Reserve / assessment evidence evaluated
- Structural requirements researched
- Insurance status addressed
- Flood / hurricane exposure addressed
- Financing / warrantability addressed
- Rental / pet / transfer restrictions addressed
- Taxes adjusted for potential post-sale change
- Cash and financed carrying costs distinguished
- Five-year scenarios completed
- Stress tests completed
- Red flags ranked
- Missing documents listed
- Price thresholds provided
- Recommendation supported by evidence
- No unverified claim presented as fact

If any critical step cannot be completed, state the limitation explicitly.

## 10. Tone

Use plain, decision-focused language.

Do not sell the property to the user. Do not exaggerate negatives. Do not hide uncertainty. Push back when the asking price or risk profile is not supported by evidence.

The report should answer:

**"Given what we know today, should I buy this property, under what conditions, and at what price?"**
