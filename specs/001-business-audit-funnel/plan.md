# Implementation Plan — Human × AI Business Audit Funnel

**Feature** `001-business-audit-funnel`  
**Date** 2026-12-16  
**Inputs** [Feature spec](spec.md) and [14-day development plan](../../14-day-development-plan.md)

## Summary

Build a separate six-page funnel in GuaranteedCRM. Reuse proven Sarahegy components and connect the €500 systeme.io purchase to a paid booking, calendar, intake and confirmation. Validate the most uncertain integration on Days 1–2, then configure and test the actual journey on Days 7–12.

## Technical Context

| Area | Decision |
| --- | --- |
| Platform | GuaranteedCRM for pages, workflows, calendar and intake. systeme.io for hosted payment. |
| Markup and behavior | Native editable content and reusable sections where available. Use semantic HTML, CSS and small progressive-enhancement scripts for approved interactions. Core copy and CTAs are rendered in HTML. |
| Storage | Payment records in systeme.io. Appointment, contact and intake records in the approved GuaranteedCRM setup. See the [data model](data-model.md). |
| Testing | Preview plus a provider-approved test order, browser and device checks, and a controlled production smoke test. See the [validation guide](quickstart.md). |
| Design | Navy and white, gold CTAs, green and amber accents, Lora and Poppins. One homepage H1, readable controls, keyboard and touch access, reduced-motion presentation, and no mobile parallax. Load media and optional motion without blocking core content. |
| Release | Three delivery stages followed by QA, consolidated revisions and release sign-off. Dates remain relative to kickoff. |

## Constitution Check

| Principle | Design review |
| --- | --- |
| Approved scope and copy | Six launch deliverables. The decision record owns copy, route and fulfillment approvals. |
| Platform reuse | Separate preview on the same stack. The developer inventories the existing funnel before copying components. |
| Accessible visitor journey | Requirements and validation cover essential content, motion, device sizes and interactions. |
| Payment before booking | The [handoff contract](contracts/funnel-handoffs.md) requires authoritative payment confirmation and protects booking entry. Production approval depends on proving this in preview. |
| Release evidence | Revision rounds, acceptance results, owner sign-off and restore instructions are in the task sequence. |

Design review found no planned exception to the constitution. Account capability and reviewer sign-off remain release dependencies.

## Project Structure

- `specs/001-business-audit-funnel/` contains the spec, [Day 1 system design](system-design.md), technical decisions, model, contracts, validation guide and tasks.
- GuaranteedCRM holds the editable pages and workflow configuration. systeme.io holds the audit product and checkout. The task list identifies the page or workflow to change.
- Maintain the [builder map](../../implementation/builder-map.md) for preview and production mappings, reusable sections and workflow setup. Record test evidence and approvals in `implementation/verification.md` as testing starts. Put any custom HTML/CSS/JS copied into the builder under `implementation/snippets/`. Keep credentials and customer records in the provider accounts.

## Delivery Milestones

| Days | Result |
| --- | --- |
| 1–2 | Access and component inventory, wireframes and content decisions, account capability checks and scope approval. |
| 3–6 | Shared page foundations and complete homepage preview, with consolidated review on Day 6. |
| 7–11 | Audit page, hosted payment, booking and intake, thank-you, About and FAQ. Complete funnel preview on Day 11. |
| 12–14 | End-to-end QA, Spec Kit convergence, revisions, release approval, publishing, smoke test and handoff. |

## Complexity Tracking

The baseline uses the existing providers and builder. Any new integration service or change to the paid booking workflow requires a recorded design and schedule decision after the Day 2 capability check.
