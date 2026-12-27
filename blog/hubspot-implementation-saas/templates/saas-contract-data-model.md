# SaaS Contract and Subscription Data Model

Reference: [MAN Digital's HubSpot implementation guide for SaaS companies](https://www.man.digital/blog/hubspot-implementation-saas)

## Account review

- [ ] Closed-won deal opened beside the signed agreement.
- [ ] Billing subscription compared with the latest Finance-approved report.
- [ ] Sales can find the agreement behind the booking.
- [ ] Customer Success can see the notice deadline and name the reviewer.
- [ ] Finance can trace the monthly rate to the subscription and terms in force.
- [ ] Each gap classed as missing evidence, missing ownership or disputed definition.

## Record map

| Record | Question it answers | What to keep | Owner | Status |
| --- | --- | --- | --- | --- |
| Company | Which customer is this? | Stable account ID, billing customer IDs | | |
| Deal | What did Sales book? | Booked value, close date, agreement link | | |
| Contract version | Which terms applied on this date? | Contract and version IDs, signed terms, effective date, term end, notice deadline, currency, recurring value, owner | | |
| Subscription | Which recurring service is active? | Billing ID, status, effective rate, link to terms | | |
| Invoice | What did Billing charge? | Invoice reference, currency, charge lines | | |

- [ ] Every subscription linked to its governing contract version.
- [ ] Customers matched on stable IDs, not email domain alone.

## Contract versions

- [ ] Where terms live decided: existing record or separate contract record.
- [ ] Portal plan, permissions and association options checked.
- [ ] Original agreement, rate and effective date kept and linked to the won deal.
- [ ] Each amendment linked to the agreement it changes.
- [ ] Signature date and effective start stored in separate fields.
- [ ] Amendment matched to the subscription it changes; other services left under their own terms.

## Field ownership and sync direction

| Field | Who can change it | Trigger | Direction | Owner |
| --- | --- | --- | --- | --- |
| | | | | |

- [ ] Approved terms sent to Billing by the commercial owner.
- [ ] Billing status, rate and references sent to HubSpot.
- [ ] Supporting billing records sent to Finance.
- [ ] Deal edits not treated as price change instructions.

## Sync tests

| Test | Expected | Actual | Fix owner |
| --- | --- | --- | --- |
| Same event sent twice | No duplicate amendment, movement or task | | |
| Older event sent after an upgrade | Current rate kept | | |
| Account link removed | Named RevOps reviewer receives unmatched event | | |

- [ ] Stable event ID stored.
- [ ] Source time, arrival time and effective time stored.
- [ ] Exception closed only when the corrected value traces back to its source.
