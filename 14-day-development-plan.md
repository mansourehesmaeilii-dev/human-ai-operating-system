# Human × AI Operating System

## 14-day funnel development plan

**Launch goal.** Give qualified SME founders and leadership teams a clear path from understanding the Human × AI offer to paying for and booking the €500 Business Audit. Build a separate funnel in GuaranteedCRM, using the Sarahegy project as the reference for page structure and reusable components. Keep systeme.io for checkout and confirm the existing calendar and intake setup during discovery.

**Customer journey.** Homepage → Business Audit → systeme.io checkout → paid booking and intake → thank-you and audit delivery instructions. About and FAQ support the decision and link back to the audit. The six planned deliverables are Home, Business Audit, Booking and Intake, Thank-you and Audit Delivery, About, and FAQ. This count treats the hosted checkout as an integration and Booking and Intake as one page or step. Confirm the exact page and route map on Day 2.

**Start condition.** Day 1 starts when approved source content, brand assets and founder portrait, GuaranteedCRM access, systeme.io product and payment access, and calendar and intake details are available. The schedule assumes timely consolidated feedback. Sara or a designated reviewer approves scope, copy, and launch readiness. The developer owns the build, integration, testing, and handoff.

## Daily schedule

| Day | Work | Deliverable or acceptance check |
| --- | --- | --- |
| 1 | Inspect the existing Sarahegy setup. Inventory reusable sections, custom HTML/CSS/JS, routes, forms, calendar, workflows, and publishing conventions. Set up a separate GuaranteedCRM preview and initialize Spec Kit for Codex in the project repository. | Baseline inventory, preview location, and draft constitution covering platform reuse, editable content, accessible motion, and verified payment before booking. |
| 2 | Map the six deliverables and the paid audit journey. Prepare desktop and mobile wireframes and a page-by-page copy inventory. Run `$speckit-specify` and `$speckit-clarify` to resolve route, copy, and purchase-flow decisions. | **Scope review.** Approve the wireframes, page map, copy sources, Phase 1 boundaries, and acceptance criteria in `spec.md`. |
| 3 | Run `$speckit-plan`, `$speckit-checklist`, `$speckit-tasks`, and `$speckit-analyze`. After review, build shared page foundations in GuaranteedCRM. | Reviewed `plan.md` and `tasks.md`, plus a reusable header, footer, CTA, spacing and navigation. Navy and white, gold CTAs, green and amber accents, and Lora/Poppins establish the visual system. |
| 4 | Implement the four-statement intro, hero, system diagram, Provocation, and Problem sections. Connect the main CTA to `/audit` and add a reduced-motion presentation. | Top of the homepage works across viewport sizes. The hero is readable without waiting for the intro, and the page has one H1. |
| 5 | Build the Big Idea sequence, operating-system cards, founder section, offers overview, scientific foundation, and agreed social proof, homepage FAQ, and closing CTA. | Complete homepage draft. Cards work with keyboard and touch. Approved sections follow the agreed order and pricing. |
| 6 | Check homepage navigation, layout, CTA behavior, motion, and readability across desktop, tablet, and mobile. Validate the sticky mobile audit CTA where appropriate. | **Homepage review.** Share the preview and collect one consolidated set of homepage revisions. Confirm the mobile layout uses no parallax. |
| 7 | Build the Business Audit page with the €500 price, two-hour format, audience fit, expected outcomes, and approved delivery promise. Connect the purchase CTA to the audit checkout and apply homepage feedback as available. | Audit page preview and a testable path from the homepage to the correct systeme.io product. |
| 8 | Configure systeme.io checkout, payment success and failure behavior, and the handoff to booking. Use the available provider-supported test setup to verify payment status and the transition to booking. | The correct amount is shown. Confirmed customers can continue to booking. Failed or canceled checkout and direct visits to the booking URL follow the agreed handling. |
| 9 | Build the paid booking and intake step. Connect the calendar, set availability and time zone, and implement the short form at the agreed point in the booking flow. Verify confirmation and recovery behavior. | A test buyer can reserve an available slot. Intake answers and the booking reach the designated records, and the confirmation includes the correct details. |
| 10 | Build the thank-you and audit delivery page and the About page. Add the agreed preparation steps, delivery expectations, founder story, credentials, and portrait. | The booked client sees clear next steps. About uses approved founder content and links to the audit. |
| 11 | Build the standalone FAQ. Review all six deliverables, navigation, and the complete preview journey with the reviewer. | **Funnel review.** Capture a consolidated revision list for each remaining page and confirm the checkout, booking, intake, and delivery wording. |
| 12 | Run end-to-end tests and `$speckit-converge`. Cover successful, failed, canceled, and retried payment, direct booking access, no available slots, form validation, intake visibility, and calendar and email confirmation. | Record the result for each core requirement. Check that returning or refreshing does not produce an unintended duplicate booking or intake record. Log gaps for correction. |
| 13 | Complete the consolidated page revisions and fix defects. Rerun failed scenarios and confirm mobile and desktop accessibility, headings, metadata, links, and performance. | **Launch review.** All six pages and the payment-to-booking journey pass acceptance. Reviewer signs off on copy, functionality, and release readiness. |
| 14 | Confirm production URL, checkout, calendar, and publishing settings. Publish after sign-off, smoke-test the live funnel under the agreed payment test procedure, and hand over editing and rollback instructions. | Live URLs, verification results, and a short handoff covering page edits, booking availability, intake review, and the previous publish state or restore procedure. If a launch blocker remains, deliver the tested preview and record the blocker. |

## Decisions to close by Day 2

- **Source conflicts.** The Word proposal defines Phase 1 scope, the stack, and delivery commitments. The linked Google Doc provides copy and interaction references. Confirm the approved homepage copy version, the hero diagram label (`Organization` or `Business Systems`), and whether the optional `/human-ai` CTA has a live Phase 1 destination. Confirm which proof and FAQ content goes on Home versus the standalone FAQ.
- **Purchase and fulfillment.** Confirm the exact €500 systeme.io product, how successful payment is verified before booking, and the calendar and intake workflow. Agree on how paid customers resume booking if interrupted or if slots are unavailable. Confirm when the report delivery window starts, what “48 hours” means, and which deliverables and guarantees are approved for publication.
- **Phase 2 boundary.** The €10K program and €50K build can appear in the homepage overview if approved. Their dedicated pages and application flows, standalone case studies, and the blog/CMS expansion belong to Phase 2. Give any Phase 1 teaser CTA an agreed destination or leave the teaser informational.

## Change control and reporting

Keep the constitution, `spec.md`, `plan.md`, and `tasks.md` under version control. Use the spec to record user stories and acceptance criteria, the plan to record GuaranteedCRM and integration decisions, and the task list to tie each change to a preview and verification result. Run `$speckit-implement` in stages for the homepage, purchase journey, and supporting pages. Save custom snippets and record builder-only changes by page and workflow so the repository helps the next editor reproduce the build. Update the affected spec and tasks when new feedback changes scope or behavior.

Send progress updates on Days 2, 4, 6, 8, 10, 12, and 14 with the preview, completed work, and any decisions or blockers. Collect one consolidated revision round per page.

## References

- [Human × AI Website Development Proposal](<C:/Users/Pentium/Downloads/Human_AI_Website_Development_Proposal.docx>)
- [GenX Funnel Final V2 — linked copy and interaction brief](https://docs.google.com/document/d/1xiyyjmi28vLSXDzhyLZbUOBqN3B-dGKxzVXzvyDBll0/edit?tab=t.oyqbufpb8z87)
- [Sara Hegy website](https://sarahegy.com/)
- [GitHub Spec Kit workflow and command reference](https://github.github.io/spec-kit/reference/agentic-sdd.html)
