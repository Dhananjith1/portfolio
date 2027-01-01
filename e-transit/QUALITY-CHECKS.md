# e-Transit demo quality checklist

## Passenger
1. Create a passenger profile using a test email and test-only password.
2. Confirm a transit card is issued and a QR is displayed.
3. Simulate a top-up and verify the balance and transaction ledger.
4. Freeze the card and confirm conductor card payment is rejected.

## Conductor
1. Sign in using the public demo workspace credentials shown on the sign-in page.
2. Open an assigned shift during the displayed schedule.
3. Record a cash fare and check the tender/change calculation.
4. Record a card fare using a seeded test card or a passenger QR in the same browser.
5. Toggle the simulated network off, record a fare, turn it back on and sync the queue.
6. Print/reprint the ticket and close the shift with a cash handover.

## Finance / Admin
1. Receive a conductor cash handover.
2. Prepare a daily batch only after the shift is closed and cash handover received.
3. Approve a batch using a different demo staff role.
4. Reverse an unbatched posted fare and check the linked reversal entry.
5. Run Settings → Workspace quality checks and inspect any review result.

## Limits
This checklist covers browser-local behaviour. It does not test production identity, a server/database, NFC hardware, bank processing, live transit feeds, concurrent users across devices or real settlement.
