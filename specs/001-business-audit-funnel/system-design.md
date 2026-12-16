# Day 1 — Human × AI funnel system design

**Status** Proposed design for review. Grounded in the [feature specification](spec.md) and [technical plan](plan.md). The existing Sarahegy build provides implementation context for CRM reuse. Account-specific configuration belongs in the [builder map](../../implementation/builder-map.md).

## Customer journey and system responsibilities

```mermaid
flowchart LR
    Visitor[Visitor] --> Home[GuaranteedCRM pages]
    Home --> Audit[Business Audit]
    Audit --> Checkout[systeme.io checkout]
    Checkout --> Payment{Verified audit payment}
    Payment -->|Confirmed| Access[GuaranteedCRM booking access]
    Payment -->|Pending or unsuccessful| Help[Payment status and recovery]
    Access --> Calendar[Calendar and intake]
    Calendar --> Confirm[Booking confirmation and preparation]
```

| Boundary | Responsibility |
| --- | --- |
| GuaranteedCRM public pages | Present the offer, show approved founder credibility and proof, and route visitors to the Audit page. |
| systeme.io | Own the €500 EUR order and payment status. |
| Existing payment handoff | Verify the correct paid order, match it to the buyer and trigger booking access once per order. The exact connection is pending account verification. |
| GuaranteedCRM calendar and intake | Own slot availability, the linked appointment and intake records, and the booking confirmation. |
| Business owner | Review paid orders that cannot proceed, resolve mismatched orders, and approve customer messages and audit delivery timing. |

## Architecture decision — Reuse the CRM workflow

**Proposed.** Build a separate funnel in GuaranteedCRM. Reuse the existing buyer, calendar, intake and notification patterns where inspection confirms that they meet the spec. Keep editable page content in native builder blocks. Reserve small custom snippets for interactions the builder cannot express cleanly, such as the intro or progressive reveal.

**Tradeoff.** Native sections make routine changes easier for the team. A copied page can retain old destinations or shared workflow references, so review each copied link and dependency before enabling it. The payment handoff depends on what the existing integration can verify. Test that boundary first and select the production workflow after the result. If the current automation cannot meet it, bring the account evidence and the staff-verified single-use link option to the reviewer. [Account decisions](research.md)

## Payment, booking and recovery

| Scenario | Expected customer experience | Proof in preview |
| --- | --- | --- |
| Correct payment succeeds | Customer gets access to book one audit. | Payment reference matches the correct product, buyer, amount and currency before access is granted. |
| Payment is pending, failed, canceled or for another item | Customer sees the agreed status or retry instructions. | Direct and checkout-return visits without confirmed payment cannot create an appointment. |
| Buyer returns after leaving checkout or booking | Buyer resumes the same paid order through the agreed recovery path. | Refresh and repeated notifications create no extra entitlement or booking. |
| Calendar is full or the selected slot is taken | Customer sees availability or the approved recovery instructions. | Another slot can be selected under the same paid order. |
| Appointment is confirmed | Customer receives appointment, preparation and approved fulfillment details. | One booking and its intake are associated with the same buyer and order. |

systeme.io documents webhook verification, and GuaranteedCRM documents generating a single-use booking link from a workflow. The preview must show that the applicable account configuration connects these steps and prevents unpaid scheduling through the ordinary calendar link. [systeme.io webhook guide](https://developer.systeme.io/docs/webhooks) · [GuaranteedCRM workflow documentation](https://guaranteedcrm.supportportal.pro/support/solutions/articles/153000222707-workflow-action-for-generating-one-time-link)

## Website design system in the builder

See the [visual direction board and recommended token system](visual-design.md) for the three design studies and component handoff.

Human × AI opens with the organizational problem and a connected five-stage process map. The framework carries the homepage’s visual identity. Place approved founder credentials and proof in the dedicated credibility section, with the longer founder story on About. Use the existing CRM feature set to build the new layouts.

| Foundation | Day 1 proposal | GuaranteedCRM implementation |
| --- | --- | --- |
| Typography | Poppins for headlines, body and controls. Lora for quotations and accents in the founder story. | Apply global typography where available. Keep meaningful heading levels and use one homepage H1. |
| Color | Navy for ink and dark panels, off-white for reading surfaces, gold for the primary CTA, restrained green and amber for accents. | Map to theme settings after checking the brand colors. Set distinct focus, error, and success styles with text or icons where needed. |
| Page rhythm | Off-white headline and action area, full-width navy process map, then contained reading sections. | Save the new reusable sections with shared spacing rules. Stack the process map on mobile with the reading order preserved. |
| Motion | Four-statement opening, restrained scroll reveals, and a readable framework diagram. | Keep hero and CTA available during animation. Support keyboard, touch and reduced motion. |
| Components | Header and footer, audit CTA, editorial split, credential group, testimonial, framework card, FAQ, checkout summary and confirmation panel. | Prefer native editable sections. Use the same button style and audit destination across Home, About and FAQ. |

## First wireframe pass

| Screen | Desktop structure | Mobile structure |
| --- | --- | --- |
| Home | Header → intro and hero with framework visual → problem and Big Idea → operating system → founder/method/offer/proof in approved order → FAQ and audit CTA. | Headline and CTA first, diagram below, framework cards stacked, approved sticky audit CTA where it does not obscure controls. |
| Business Audit | Offer, fit and outcome on the left, with €500, two hours and the purchase CTA in a summary on the right. | Price, format and purchase CTA visible before secondary detail. Follow with fit, process and expected results. |
| Booking and Intake | Calendar as the main task, with appointment context and the intake arranged in the approved sequence. | Show time zone next to the slots. Keep intake labels, validation and confirmation in one reading column. |
| Thank-you | Confirmation followed by appointment details, preparation and approved report delivery. | Use the same order in a single column. |

## First implementation checkpoint

Create the separate preview and inspect the existing reusable CRM components. Start by styling a new header, footer, hero and audit CTA. Independently verify the payment-to-booking path using the existing integration. Record the observed page URLs, workflow/calendar names and what happened for a paid order, a direct unpaid visit and a retry in the [builder map](../../implementation/builder-map.md) and [validation guide](quickstart.md).
