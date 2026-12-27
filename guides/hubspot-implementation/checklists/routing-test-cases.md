# Routing and Handoff Test Cases

Reference: [MAN Digital HubSpot Implementation Guide](https://www.man.digital/guides/hubspot-implementation)

| ID | Test | Owner | Expected result | Hold launch if |
| --- | --- | --- | --- | --- |
| RT-01 | Lead with known country and territory | Sales Ops | Assigned to correct rep | Wrong rep or no owner |
| RT-02 | Lead with no country value | Sales Ops | Routed to monitored fallback queue | Lead has no owner |
| RT-03 | Closed-won deal with signed scope and start date | CS Lead | CS accepts without contacting rep | Side spreadsheet needed |
| RT-04 | Closed-won deal with start date removed | CS Lead | CS returns deal to Sales; fix is visible | Deal accepted incomplete |
| RT-05 | Deal with unapproved discount | Sales Manager | Approval step triggers | Deal advances unapproved |
| RT-06 | Restricted record opened by unauthorised user | IT | Access denied | Record visible or editable |
| RT-07 | Report totals by owner, company, region | Finance | Counts, currency, totals match | Any mismatch |
| RT-08 | Spot-check high-value deals vs signed proposal | Finance | Values match | Any mismatch |
| RT-09 | Rollback rehearsal | IT | Steps run; pause authority named | No named owner |
| RT-10 | AI brief with a date omitted (if AI in scope) | Team Lead | Field left blank | Value invented |
| RT-11 | AI connector write action (if in scope) | Admin | Needs user approval; audit log shows user and record ID | Write without approval or log |

## Sign-off

- [ ] Process owners
- [ ] Finance
- [ ] IT
- [ ] Executive sponsor
