# Preview and release validation

Use the separate GuaranteedCRM preview, the approved test checkout method and a test-only
calendar slot. Obtain the six preview URLs, reviewer-approved copy, and access to check provider
records. Run these scenarios manually and record the environment, tested page or workflow, and
outcome in `implementation/verification.md`.

| Check | Steps and expected result |
| --- | --- |
| Q01 Paid happy path | On desktop and mobile, open Home → Audit. Confirm €500 and the right product. Complete test payment, select a slot, submit intake, and verify the booking and intake in the destination records. Check the confirmation and thank-you guidance. |
| Q02 Negative payment and direct visit | Try pending, failed, canceled and unrelated payment states plus a fresh browser visit to booking. Each attempt prevents booking and provides the expected recovery or exit. |
| Q03 Paid recovery and retries | Leave after payment, then return using the agreed recovery path. Repeat the payment notification in a provider-supported test, refresh or revisit during booking, and retry intake. Verify one intended booking and intake. |
| Q04 Calendar and intake errors | Try a full calendar, a slot that becomes unavailable, and incomplete intake. Check next steps, field feedback, time zone consistency and association with the paid customer. |
| Q05 Homepage and supporting pages | Check all six pages at desktop, tablet and mobile sizes. Review headings, links, CTA destinations, copy, price, responsiveness and readability. Check the intro, keyboard, touch and reduced motion. Validate that the sticky CTA does not obstruct controls. |
| Q06 Editor and release handoff | Have the designated editor locate editable sections, calendar availability, intake and restore instructions. Confirm each page received its revision round and release sign-off is recorded. |

After publishing, repeat the approved production smoke test for routes, checkout destination,
booking gate and notifications. If the live funnel fails a critical check, follow the approved
restore procedure and record the blocker.
