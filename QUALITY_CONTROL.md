# Research Delivery Quality-Control Standard

**Applies to:** Any future public-record or public-source research deliverable.
**Status:** Internal draft; not yet tested on a paid customer project.

## Record-level fields

Every output row should contain:

- `record_id`: stable identifier within the deliverable.
- `subject_type`: organization, property, filing, permit, contract, or other explicitly scoped type.
- `subject_name`: exact name as represented by the source.
- `jurisdiction`: state, county, city, or other relevant authority.
- `field_name` / structured output columns: only fields agreed in scope.
- `field_value`: extracted value; never infer a missing value.
- `source_url`: direct public source URL, not a search-results URL where a direct source exists.
- `source_title`: source page/document title.
- `retrieved_on`: date checked.
- `verification_status`: VERIFIED, NOT_FOUND, AMBIGUOUS, INACCESSIBLE, or OUT_OF_SCOPE.
- `evidence_note`: short explanation of what the source explicitly establishes.
- `review_status`: NOT_REVIEWED, CHECKED, or NEEDS_REVIEW.

## Required rules

1. Never invent or infer a value to fill a blank.
2. Preserve the source's wording where a normalized interpretation could change meaning.
3. Distinguish "not found" from "does not exist."
4. Distinguish "inaccessible" from "not found."
5. If two sources conflict, preserve both sources and mark AMBIGUOUS.
6. Prefer official primary sources for government records.
7. Record a direct source link for every material factual claim.
8. Do not collect sensitive personal data or unnecessary individual-level details.
9. Do not bypass logins, CAPTCHAs, paywalls, or other access controls.
10. Respect source terms, rate limits, robots guidance where applicable, and reasonable request rates.
11. Never make legal, financial, title, compliance, or safety conclusions.
12. Separate automated extraction from human verification; automation alone is not proof.

## Batch QA

Before delivery:

- [ ] All requested columns are present and consistently typed.
- [ ] Every non-empty factual value has a source.
- [ ] Every row has a verification status.
- [ ] Missing, ambiguous, inaccessible, and out-of-scope cases are not conflated.
- [ ] Duplicates are checked using a documented key.
- [ ] Dates, addresses, identifiers, and names are normalized without destroying source values.
- [ ] A sample of rows has been independently rechecked against source pages.
- [ ] Any extraction failures and coverage limits are disclosed.
- [ ] The final file opens and imports correctly.
- [ ] No secrets, credentials, or unnecessary personal data are included.

## Metrics to record per experiment

- Total records requested.
- Records completed.
- Verified / not found / ambiguous / inaccessible counts.
- Independent QA sample size and error count.
- Time spent acquiring, processing, reviewing, and packaging.
- Rework / revision count.
- Actual revenue, fees, and direct costs (only after a paid project).
- Net profit and effective hourly return.

A deliverable must not be described as "verified" unless the relevant source was actually checked.
