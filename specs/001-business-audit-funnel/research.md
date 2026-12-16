# Decisions and account verification

## Approved inputs and Day 2 decisions

**Decision.** Use the [14-day plan](../../14-day-development-plan.md) as the schedule, the Word
proposal for launch scope and commitments, the [GenX copy brief](https://docs.google.com/document/d/1xiyyjmi28vLSXDzhyLZbUOBqN3B-dGKxzVXzvyDBll0/edit?tab=t.oyqbufpb8z87)
for creative requirements, and the existing Sarahegy configuration for platform reuse.
Dedicated Phase 2 pages stay outside the launch. A higher-ticket teaser may appear on Home with
approved wording and a working destination, or as informational copy.

**Decision due.** Sara or the reviewer confirms the homepage copy version, diagram label
(`Organization` or `Business Systems`), proof and FAQ placement, secondary CTA, and the route map.
The primary audit route is `/audit`. Withhold optional links and unsupported claims from public copy
until approved. Confirm report formats, the start and meaning of the delivery window, and any
guarantees before publishing affected copy.

## Payment and booking

**Decision.** Test an existing authenticated payment-to-CRM integration first. Its expected
behavior is to confirm the correct paid order, associate the corresponding customer, and grant
single-use booking access. systeme.io documents signed sale webhooks and GuaranteedCRM documents
workflow-generated one-time calendar links. A checkout return URL alone does not verify a
payment. The platform documentation does not establish that this account has a compatible
authenticated integration. [systeme.io webhooks](https://developer.systeme.io/docs/webhooks)
[GuaranteedCRM one-time link workflow](https://guaranteedcrm.supportportal.pro/support/solutions/articles/153000222707-workflow-action-for-generating-one-time-link)

**Decision due.** On Days 1–2, the developer and account owners check the exact €500 product,
actual test procedure, existing integration, event authentication, contact matching, repeated
events, single-use behavior and direct access to the underlying calendar. Confirm the buyer
recovery experience, form timing, destination records, time zone, availability and confirmation.
If the native configuration cannot meet the acceptance criteria, document the result before
choosing a revised workflow. A staff-verified single-use link is a candidate if the reviewer
approves the timing and customer experience. A new integration service requires scope review.
Unproven payment gating blocks launch. [GuaranteedCRM linked calendar forms](https://guaranteedcrm.supportportal.pro/support/solutions/articles/153000205471-how-to-link-a-custom-form-to-your-calendar)

## Builder and release

**Decision.** Build in a separate preview, keep editable content in the builder, and use the
project repository for custom snippets, configuration mappings and proof of acceptance. Avoid a
platform or framework migration since this delivery reuses the existing stack.

**Decision due.** Confirm the preview and production locations, owner permissions, publish or
restore mechanism, and production smoke test method before release.
