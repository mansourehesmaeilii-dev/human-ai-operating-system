# Feature Specification — Human × AI Business Audit Funnel

**Feature** `001-business-audit-funnel`  
**Created** 2026-12-16  
**Status** Draft for scope review  
**Input** [14-day development plan](../../14-day-development-plan.md)

## User Scenarios & Testing

### User Story 1 — Find and book the €500 Business Audit (P1)

As a qualified SME founder or leadership team member, I want to assess the offer, pay, choose a
slot, and supply the requested intake information so that I can prepare for the audit.

**Why this priority**  
A completed paid booking is the launch conversion goal.

**Independent test**  
Start on the audit landing page with a test customer and calendar slot. Verify the purchase,
booking, intake record, confirmation, and delivery instructions.

**Acceptance scenarios**

1. Given the Audit page, when a visitor selects the purchase CTA, then the €500 audit checkout opens.
2. Given confirmed payment for the audit, when the buyer continues, then they can select an available
   slot in the displayed time zone and submit the requested intake.
3. Given an unpaid, pending, failed, or canceled purchase, when the visitor attempts to schedule or
   opens the booking route directly, then booking is unavailable and the visitor receives a next step.
4. Given a paid customer with no slot or an interrupted return, when the customer resumes or follows
   the recovery instructions, then they can continue the existing purchase journey.
5. Given a completed booking, when the client views the confirmation, then they receive appointment
   details, preparation steps, and the approved report delivery timing.

### User Story 2 — Understand the Human × AI offer (P2)

As a new visitor, I want to understand the approach and see evidence of the founder’s experience
so that I can decide whether the audit is relevant.

**Why this priority**  
The homepage creates the path from first visit to the offer.

**Independent test**  
Visit the homepage on desktop and mobile, review the approved narrative, navigate by keyboard, and
follow the primary CTA to the audit route.

**Acceptance scenarios**

1. Given a first visit, when the homepage opens, then the intro presents the four approved
   statements and the hero and primary CTA are available during the intro.
2. Given a keyboard, touch device, or reduced-motion preference, when the visitor moves through the
   interactive sections, then each essential message and action is available.
3. Given the hero or closing CTA, when the visitor selects the audit action, then the Audit page opens.

### User Story 3 — Build confidence before purchase (P3)

As a visitor considering the audit, I want to read about the founder and see answers to common
questions so that I can make an informed booking decision.

**Why this priority**  
About and FAQ address credibility and practical concerns that may stop a visitor from purchasing.

**Independent test**  
Open About and FAQ directly, locate the approved founder and audit information, and follow each
page’s audit CTA.

**Acceptance scenarios**

1. Given About, when a visitor reads the page, then the approved founder story, portrait, credentials,
   and approach are available with a route to the audit.
2. Given FAQ, when a visitor reviews the approved answers, then they can understand the price,
   booking and preparation process, and fulfillment expectations and continue to the audit.

### Edge Cases

- Pending, failed, canceled, or unrelated payments cannot grant a booking.
- Refresh and retries preserve the existing journey and avoid unintended duplicate bookings and
  intake submissions.
- A slot selected by another client before confirmation returns the buyer to slot selection.
- Invalid or incomplete intake receives actionable field feedback and can be corrected.
- Ineligible booking links and unavailable slots display the approved recovery path.
- Optional CTAs lead to an approved destination or stay absent until a destination is available.

## Requirements

### Functional Requirements

- **FR-001** — Deliver Home, Business Audit, Booking and Intake, Thank-you and Audit Delivery, About,
  and FAQ. Booking and Intake is one deliverable and hosted checkout is an integration.
- **FR-002** — Home presents the approved four-statement intro, hero, framework diagram, Provocation,
  Problem, Big Idea, operating-system cards, founder and offer sections, scientific foundation,
  agreed proof and FAQ, and closing CTA in the approved order.
- **FR-003** — Primary homepage, About, and FAQ audit CTAs lead to `/audit`. The hero has one H1.
- **FR-004** — The Audit page explains the €500 offer, two-hour format, audience fit, outcomes, and
  approved delivery promise, and opens checkout for the correct item.
- **FR-005** — Successful payment for the specific audit must be verified before a customer can book.
  Incomplete purchases receive a next step. Paid buyers can recover an interrupted journey.
- **FR-006** — A paid customer can select an available appointment in the displayed time zone and
  complete the approved intake. The owner can locate the booking and associated responses.
- **FR-007** — Booking and intake retries must avoid unintended duplicates. Buyers can recover from
  no availability, slot contention, and invalid intake.
- **FR-008** — The booked customer receives confirmation with appointment details and next steps.
  The thank-you page explains preparation, deliverables, and approved report timing.
- **FR-009** — About presents the founder story, portrait, credentials and approach. FAQ answers the
  approved questions on offer, purchase, scheduling, preparation and delivery.
- **FR-010** — All launch pages are usable on desktop, tablet and mobile. Keyboard and touch can
  operate published controls. Reduced-motion users can access essential content. Mobile uses no
  parallax. An approved sticky CTA cannot obstruct content or controls.
- **FR-011** — The team can edit page content and review bookings and intake after handoff.
  Launch review includes one consolidated revision round per page and recorded acceptance results.

### Key Entities

- **Audit order** — Customer reference, product, amount, currency, and payment status.
- **Audit appointment** — Order reference, customer reference, selected time and time zone,
  calendar booking reference, and booking status.
- **Audit intake** — Approved responses linked to the buyer and appointment, with submission status.
- **Booking confirmation** — Appointment details and approved preparation and fulfillment instructions.

## Success Criteria

### Measurable Outcomes

- **SC-001** — A test customer completes purchase, booking, and intake and receives confirmation
  on both desktop and mobile.
- **SC-002** — All pending, failed, canceled, unrelated-payment, and unpaid direct-visit checks
  prevent booking. Paid recovery and retry checks produce one intended booking and intake record.
- **SC-003** — All six page previews pass the agreed viewport, navigation, heading, and link checks.
  The homepage intro and interactive sections pass keyboard, touch, and reduced-motion checks.
- **SC-004** — The reviewer completes one consolidated revision round for each page. The site editor
  can locate content, calendar availability, intake records, and restore instructions at handoff.

## Assumptions

- Sara or a designated reviewer owns copy, scope and release approval. Platform owners provide
  access, the correct product, test arrangements, and the calendar and intake details.
- The proposal determines Phase 1. Dedicated higher-ticket offer pages, applications, standalone
  case studies, and blog/CMS expansion are Phase 2.
- Day 2 decisions cover the final copy version, hero diagram label, secondary CTA, proof placement,
  exact route map, and fulfillment wording. Until approved, optional links and claims are omitted
  from public copy. See the [decision and verification record](research.md).
- The 14-day clock starts when the proposal prerequisites are available. Calendar dates are assigned
  at kickoff.
