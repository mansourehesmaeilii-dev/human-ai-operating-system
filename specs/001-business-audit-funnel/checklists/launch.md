# Launch Requirements Checklist — Business Audit Funnel

**Purpose** Review requirements for copy, checkout, booking and release before implementation.  
**Created** 2026-12-16  
**Feature** [Specification](../spec.md)

**Review ownership** The project reviewer checks each item once satisfied that the requirement is
adequately specified. A checked item records requirements approval.

## Scope and copy

- [ ] CHK001 Are the six deliverables and all destinations defined, including the treatment of the external checkout and optional CTAs? [Spec FR-001, FR-003, FR-004]
- [ ] CHK002 Does the copy approval record identify the preferred hero diagram label, proof and FAQ placement, and delivery promise? [Spec FR-002, FR-008, FR-009]

## Checkout and booking

- [ ] CHK003 Does the handoff define how confirmed payment is established and how invalid or repeated events are handled? [Spec FR-005, FR-007]
- [ ] CHK004 Are the time zone, slot search, paid recovery, intake timing and appointment association defined for the actual calendar configuration? [Spec FR-006, FR-007]
- [ ] CHK005 Do the confirmation requirements distinguish a completed booking from an unpaid or incomplete visit? [Spec FR-005, FR-008]

## Accessibility and delivery

- [ ] CHK006 Do the interaction requirements specify keyboard, touch and reduced-motion behavior for essential content? [Spec FR-002, FR-010]
- [ ] CHK007 Are the test evidence, single consolidated revision per page and editor handoff requirements clear? [Spec FR-011, SC-001–SC-004]

## Notes

The build workflow reads these markers as a review gate. Leave account-specific items open until
the evidence and approval are recorded in [research.md](../research.md).
