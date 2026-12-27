# Plan Checklist by ARC Stage

Reference: [MAN Digital's HubSpot implementation plan and ARC template](https://www.man.digital/blog/hubspot-implementation-plan)

## Name the owners

- [ ] Revenue sponsor: scope and launch decisions.
- [ ] Client RevOps lead: tracker, tests, pilot clearance, handover.
- [ ] Finance lead: field definitions, source disputes, record match sign-off.
- [ ] Systems lead: access, integration tests, if in scope, recovery plan.
- [ ] Sales lead: sellers locate signed agreements and hand over complete deals.
- [ ] Customer Success lead: receiving owner can find the account owner and next action.

## Architect

- [ ] First cohort named, with exclusions.
- [ ] Release wave order set.
- [ ] Source of record named for each field in scope.
- [ ] Billing dates and contract dates kept as separate fields.
- [ ] Access checks done for each role.
- [ ] Acceptance tests written, including one valid record and one disputed value.
- [ ] Charter drafted with cohort, exclusions, sources, owners, tests and approver.
- [ ] **Gate:** revenue sponsor approves scope; configuration starts only after that. Hold while any source, access check or test owner is unnamed.

## Before the pilot window

- [ ] Seller opens a signed agreement from their usual account.
- [ ] Finance shows where it checks recurring value and renewal date.
- [ ] Systems lead checks identifiers and required fields against the import requirements.
- [ ] Reviewers and configurators both have time booked.
- [ ] Dates reviewed against assumptions: unsigned scope, failed pilot test, unproven recovery.

## Run: pilot

- [ ] Sample covers a standard deal, an amended deal and a deal with no source reference.
- [ ] Deal Record ID mapped when updating existing deals.
- [ ] Source extract kept beside pilot results.
- [ ] Finance traces recurring value and renewal date to the signed agreement.
- [ ] Setup fees excluded from recurring value.
- [ ] Customer Success finds the next action without asking the seller.
- [ ] Disputed dates flagged; dependent customer reminders held.
- [ ] **Gate:** RevOps clears the pilot after Finance and user checks pass.

## Run: release and handover

- [ ] Release record filled: cohort, check, status, evidence, owner, next review.
- [ ] Go, Hold, Pause and recover, Resume rules agreed and owners named.
- [ ] Fallback route agreed for Sales, Finance and Customer Success during a pause.
- [ ] **Gate:** sponsor signs the release record, naming the cohort it covers.
- [ ] First live checks run with Finance and Customer Success.
- [ ] **Gate:** client RevOps signs the handover after live checks pass.

## Compound

- [ ] Cohort is live, stable and has a support owner.
- [ ] Baseline metric recorded with both counts, percentage and period.
- [ ] Backlog ranked with named owners.
- [ ] Threshold agreed before testing a change.
- [ ] Change tested on a valid record and a disputed value.
- [ ] Before and after compared over equal periods.
- [ ] **Gate:** business approver signs keep, revise or roll back.
