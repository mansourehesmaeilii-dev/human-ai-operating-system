# Day 1 — GuaranteedCRM builder map

**Status** Design baseline drafted. The project owner confirmed that the CRM has the same feature set as the previous build. Account inspection is pending. The referenced builder did not open an authenticated editor in this session.

**Reference** Use the existing Sarahegy build to inventory reusable CRM features, page primitives, calendar and intake settings, and workflows. Use the [Human × AI visual design](../specs/001-business-audit-funnel/visual-design.md) for styling, and the [GenX copy brief](https://docs.google.com/document/d/1xiyyjmi28vLSXDzhyLZbUOBqN3B-dGKxzVXzvyDBll0/edit?tab=t.oyqbufpb8z87) for wording, approved proof, and section order.

## Page and workflow inventory

| Asset | Proposed CRM object and reuse | Confirm inside the account |
| --- | --- | --- |
| Funnel preview | Separate Human × AI funnel and preview URL in GuaranteedCRM | Correct location, draft creation access, preview URL, and publish/restore controls |
| Home | New landing page using reusable header, section, button and footer patterns | Which sections are saved templates, editable native elements, or custom code |
| Business Audit | Native offer page at `/audit`, with a CTA to systeme.io | Exact audit product, €500 EUR, test checkout, and success/failure configuration |
| Booking and Intake | Paid booking step with an existing calendar pattern and attached or linked intake form | Single-use link workflow, ordinary calendar URL behavior, availability, time zone, fields, and appointment linkage |
| Thank-you and Audit Delivery | Native confirmation page plus the chosen booking notification | Where booking confirmation originates, the approved message and report timing, and whether any reminders already exist |
| About | Founder portrait, editorial split layout and credential blocks | Approved portrait, credentials, and draft route |
| FAQ | Native accordion or simple question-and-answer sections | Keyboard and touch behavior, approved answers, and draft route |
| Payment handoff | Reuse the authenticated integration if it confirms this order and can start the booking workflow | Connection owner, order/user matching, duplicate handling, event history and paid recovery |

## Account walkthrough

1. Open the Sarahegy builder. Identify reusable header/footer, section layouts, testimonial blocks, buttons and custom snippets. Record each source by its exact page or object name.
2. Review the calendar and attached forms. Record configuration and object names without copying client responses, email addresses, or credentials.
3. Identify the existing purchase workflow and the mechanism that confirms a payment before offering a booking. Trace one provider-approved test order through CRM before selecting the production configuration.
4. Record the new preview URL and which copied assets can be edited independently of Sarahegy. Check the inherited links, calendar, form, workflow references and custom code before enabling the preview flow.

**Day 1 status.** The public site patterns and proposed reuse map are documented. Preview location, asset IDs, exact product, calendar and form configuration remain unverified. Use this map for [Spec Kit tasks T001–T003](../specs/001-business-audit-funnel/tasks.md).
