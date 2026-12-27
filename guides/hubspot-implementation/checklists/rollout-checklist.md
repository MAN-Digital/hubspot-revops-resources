# Rollout Checklist by ARC Stage

Reference: [MAN Digital HubSpot Implementation Guide](https://www.man.digital/guides/hubspot-implementation)

## Pillar 1: Architect (Steps 1 and 2)

### Step 1: Map the current process
- [ ] Confirm project objectives, scope boundaries, governance and executive sponsor.
- [ ] Map one complete deal end to end: Marketing to Sales, Sales to Customer Success, and Customer Success to Support or Sales.
- [ ] Inventory all existing systems, data sources, forms and manual spreadsheets.
- [ ] Reconcile shared definitions (for example, what Marketing counts as a qualified enquiry vs what Sales accepts).
- [ ] Identify where leads currently sit with no owner and agree fallback queue rules.
- [ ] **Quality gate:** Executive sponsor, process owners and IT sign off the current-state map and first-release scope.

### Step 2: Design the future setup
- [ ] Define the target revenue process, lifecycle stages and pipeline exit criteria.
- [ ] Document the CRM data model (objects, associations, required fields and unique source IDs).
- [ ] Define the Friday-to-Monday handoff requirements: signed scope, start date and next customer action.
- [ ] Confirm reporting and forecast requirements with Finance and commercial leadership.
- [ ] Test the chosen HubSpot edition against your hardest real-world use case before committing to the build.
- [ ] **Quality gate:** RevOps, IT and business leads sign off the target design and solution blueprint before configuration begins.

---

## Pillar 2: Run (Steps 3 and 4)

### Step 3: Configure HubSpot and train the first team
- [ ] Configure objects, custom properties, pipelines, lifecycle stages, routing workflows and dashboards.
- [ ] Configure role-based access permissions and restricted record views.
- [ ] Populate HubSpot Growth Context with verified ICP, product and process definitions (if AI tools are in scope).
- [ ] Run role-based practice exercises in pairs rather than generic software demos:
  - [ ] **Marketing Ops:** Route leads with and without country values to the right rep or fallback queue.
  - [ ] **Sales:** Prepare a closed-won handoff containing signed scope and a dated next action.
  - [ ] **Customer Success:** Accept one complete deal and return one incomplete deal missing a start date.
  - [ ] **Service:** Escalate an out-of-scope ticket with full history and reason.
  - [ ] **Managers:** Review pipeline and reconcile totals against Finance figures.
- [ ] **Quality gate:** RevOps and implementation lead confirm configuration is complete and ready for User Acceptance Testing (UAT).

### Step 4: Pilot and validate
- [ ] Pilot with one sales team against launch criteria agreed before the pilot starts.
- [ ] Run every case in [routing-test-cases.md](./routing-test-cases.md).
- [ ] **Quality gate:** Process owners, Finance, IT and the executive sponsor sign off go-live readiness.

---

## Pillar 3: Compound (Step 5 and Post-Launch Adoption)

### Step 5: Roll out and stabilise
- [ ] Deliver role-based training packs and playbooks to remaining teams.
- [ ] Run hypercare support and log every returned handoff or permission issue.
- [ ] Retire legacy spreadsheets only after Finance and RevOps reconcile live HubSpot forecasts.

### Day 30 adoption check
- [ ] Count the share of users in each role completing core tasks unaided.
- [ ] Audit returned handoffs (count every return, even when fixed within minutes).
- [ ] Resolve permission blocks before scheduling extra user training.

### Day 60 adoption check
- [ ] Measure first-time handoff acceptance rate by team.
- [ ] Measure average time staff spend correcting incomplete or mislinked records.
- [ ] Review AI brief accuracy and connector audit logs (if enabled).

### Day 90 adoption check and quarterly improvement
- [ ] Confirm routine tasks run inside HubSpot without parallel spreadsheets.
- [ ] Review KPI dashboards with RevOps and commercial leadership.
- [ ] Prioritise the next quarter's optimisation backlog based on measured adoption gaps.

---
