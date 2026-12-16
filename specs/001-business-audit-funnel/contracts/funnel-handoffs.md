# Funnel page and integration contracts

| Handoff | Expected behavior | Recovery |
| --- | --- | --- |
| Home, About or FAQ → Audit | The primary conversion action opens `/audit`. The visitor can see the price, format, and expected outcome before checkout. | Fix stale links before release. Optional CTAs require an approved destination. |
| Audit → checkout | The purchase CTA opens the verified €500 EUR audit product. | Correct mismatched product configuration before release. Failed or canceled buyers receive retry guidance. |
| Checkout → booking | The trusted handoff verifies the paid product and matches the buyer before issuing or restoring single-use booking access. Use the verified order reference to prevent duplicate grants from repeated notifications. | Provide the agreed resume path to paid buyers. Invalid or unpaid direct visits cannot reach a usable booking control. |
| Booking → intake | The buyer selects an available slot in a stated time zone and completes the approved short intake at the agreed point. Booking and responses link to the intended buyer and order. | Handle an unavailable slot, invalid fields and repeated submissions while preserving the paid journey. |
| Booked → thank-you and confirmation | A confirmed buyer sees preparation and fulfillment information. The confirmation includes the booking details and approved next steps. | Give a route to support or resumption after any interruption. A generic page visit cannot claim booking success. |

**Route map.** Home and `/audit` are the planned public entry points. Confirm the final paths for
About, FAQ, Booking and Intake, and Thank-you on Day 2. The hosted checkout is external. Record the
exact production destinations in the builder map after the account owner verifies them.
