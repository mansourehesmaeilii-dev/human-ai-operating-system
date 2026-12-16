# Tasks — Human × AI Business Audit Funnel

**Input** [Specification](spec.md), [technical plan](plan.md), [validation guide](quickstart.md)  
**Schedule** [14-day development plan](../../14-day-development-plan.md)

Tasks are grouped by user-story priority. Execute work in the day ranges shown below. A builder
task changes the named page or workflow in the preview and records its configuration in
`implementation/builder-map.md`. Record acceptance and approvals in
`implementation/verification.md`.

## Phase 1 — Setup (Day 1)

- [ ] T001 Confirm required content, assets, platform access, test method and reviewer. Record readiness and missing access in `implementation/builder-map.md` (FR-001, FR-011).
- [ ] T002 Inventory the Sarahegy sections, code, routes, workflows, forms, calendar and publish conventions and record the separate preview location in `implementation/builder-map.md` (FR-001).

## Phase 2 — Foundations (Days 1–3)

- [ ] T003 Validate the proposed payment and booking handoff against the account and record product, authentication, matching, duplicate handling, direct-access behavior and recovery in `research.md` (FR-005–FR-007).
- [ ] T004 Prepare desktop and mobile wireframes and approve the route map, copy inventory, intake timing and fields, report wording and scope decisions in `research.md` (FR-001–FR-010).
- [ ] T005 Record scope and requirements review and resolve affected items in `checklists/launch.md`. A blocked decision delays the affected build task (FR-011).
- [ ] T006 Build the shared header, footer, navigation, CTA styles, typography and responsive foundations. Record the shared configuration in `implementation/builder-map.md` (FR-001, FR-003, FR-010).

## Phase 3 — User Story 1: Book the Business Audit (P1, Days 7–10)

**Goal** Complete a paid booking and intake from the audit page.  
**Independent test** Open `/audit` directly and run Q01–Q04 from the validation guide.

- [ ] T007 [US1] Build `/audit` with approved audience, outcomes, €500, two-hour format, report promise and correct checkout CTA. Record the page in `implementation/builder-map.md` (FR-001, FR-004).
- [ ] T008 [US1] Configure the systeme.io audit checkout and its confirmed, pending, failed and canceled handling. Map the paid order to a verified single-use booking entitlement in `implementation/builder-map.md` (FR-004, FR-005).
- [ ] T009 [US1] Configure booking access, availability, time zone, intake validation, and paid recovery. Record appointment and intake associations and retry behavior in `implementation/builder-map.md` (FR-001, FR-005, FR-006, FR-007).
- [ ] T010 [US1] Configure the booking confirmation and build the thank-you page with approved preparation and report delivery details in `implementation/builder-map.md` (FR-001, FR-008).
- [ ] T011 [US1] Run Q01–Q04 using preview accounts and record the order, calendar, receipt and intake checks in `implementation/verification.md` (FR-004–FR-008, SC-001, SC-002).

## Phase 4 — User Story 2: Understand the offer (P2, Days 4–6)

**Goal** Explain the Human × AI approach and send eligible visitors to the audit.  
**Independent test** Run the homepage portion of Q05. Verify the CTA destination and repeat the click-through after the audit page is available.

- [ ] T012 [US2] Build Home’s four-statement intro, hero, diagram, Provocation and Problem. Capture the page map and custom snippets under `implementation/` (FR-001–FR-003, FR-010).
- [ ] T013 [US2] Build the Big Idea, operating-system cards, founder, offers, scientific foundation, agreed proof and FAQ, and closing CTA. Record the sections in `implementation/builder-map.md` (FR-002, FR-003, FR-010).
- [ ] T014 [US2] Check Home across viewport, keyboard, touch and reduced-motion modes and share the Day 6 preview. Record the consolidated homepage feedback in `implementation/verification.md` (FR-010, FR-011, SC-003).

## Phase 5 — User Story 3: Build confidence (P3, Days 10–11)

**Goal** Give visitors the founder context and answers they need to proceed.  
**Independent test** Open About and FAQ directly and run the relevant portions of Q05.

- [ ] T015 [US3] Build About with the approved portrait, founder story, credentials, positioning, and audit CTA. Record its route in `implementation/builder-map.md` (FR-001, FR-003, FR-009).
- [ ] T016 [US3] Build the standalone FAQ with approved purchase, booking and fulfillment answers and an audit CTA. Record its route in `implementation/builder-map.md` (FR-001, FR-003, FR-009).
- [ ] T017 [US3] Verify supporting-page content, device layout, access and audit links. Record results in `implementation/verification.md` (FR-009, FR-010, SC-003).

## Phase 6 — Polish, review and release (Days 11–14)

- [ ] T018 Review the six-page preview on Day 11. Record feedback and one consolidated revision list per page in `implementation/verification.md` (FR-011, SC-004).
- [ ] T019 Run full Q01–Q05 on Day 12 and run `$speckit-converge` after the implementation pass. Record gaps and evidence in `implementation/verification.md` (FR-001–FR-010, SC-001–SC-003).
- [ ] T020 Complete the consolidated revisions and fix and rerun failed checks. Review headings, metadata, links, mobile CTA, accessible controls and page responsiveness. Record Day 13 sign-off in `implementation/verification.md` (FR-001–FR-011, SC-001–SC-004).
- [ ] T021 Confirm the editor handoff using Q06, publish after sign-off, and smoke-test the live flow. Record live destinations and restore instructions in `implementation/builder-map.md` and results in `implementation/verification.md` (FR-011, SC-004).
- [ ] T022 Send updates on Days 2, 4, 6, 8, 10, 12 and 14. Track preview links, completed work, decisions and blockers in `implementation/verification.md` (FR-011).

## Dependencies and execution order

- Days 1–3 cover Setup and Foundations. Prove eligibility and account capability before configuring
  the paid handoff. Copy and route decisions can progress alongside account discovery. Consolidate
  results in one pass when two tasks feed the same record.
- Build Home first on Days 4–6 as scheduled. Draft the audit page and provider configuration
  independently once scope and account checks are settled. Complete and verify the core paid
  journey on Days 7–10.
- Build About alongside the thank-you page once copy is approved and finish FAQ on Day 11.
  Confirm links across all stories before the Day 11 review.
- The earliest independently testable conversion slice is the Audit page through confirmation
  (US1). The Phase 1 release requires all three stories and sign-off. Keep the tested preview
  available if a launch blocker prevents publishing.
