# Funnel records and states

| Record | Minimum fields | Source of record |
| --- | --- | --- |
| Audit order | Provider order reference, product reference, €500 in EUR, payment status, customer reference | systeme.io |
| Booking entitlement | Order and customer references, booking access status, redemption result | Verified payment handoff and booking workflow |
| Audit appointment | Booking reference, associated buyer and order, slot, displayed time zone, appointment status | Approved GuaranteedCRM calendar |
| Audit intake | Buyer and booking references, approved response fields, completion status | Approved GuaranteedCRM calendar form or linked intake record |
| Customer confirmation | Booking reference, appointment details, approved next steps, dispatch status where available | Calendar notification or approved workflow |

- Only the correct confirmed order may enable booking. Pending, canceled or failed purchase
  states route to the agreed recovery path.
- An entitlement can be issued or recovered before booking and is consumed on successful booking.
  Repeated payment notifications, refreshes and re-entry must preserve the intended outcome.
- Slot selection and booking confirmation are distinct. A lost slot returns the buyer to selection.
- The approved intake configuration defines required fields and limits. A corrected or repeated
  submission stays associated with the intended appointment.
- Record cross-provider associations without putting private order or intake contents into the
  project repository or exposing them on public confirmation pages.
