# e-Transit — Smart Transit Ecosystem

A Sri Lanka-focused browser prototype for a contactless transit-card and fare-collection workflow.

## Product areas
- Passenger registration, sign-in, card balance, QR display and card controls
- Conductor shifts, point-of-sale fare calculation and ticket printing
- Card and cash fare recording, simulated offline queue and manual sync
- Route, stop, fleet, duty and conductor administration
- Fare ledger, refund/reversal records, cash handover and settlement review
- CSV reports, JSON backup/restore and local data-integrity checks

## Run
Open the GitHub Pages URL: https://dhananjith1.github.io/portfolio/e-transit/

## Demo boundaries
This is a completed interactive prototype, not a live transport/payment deployment. It does not connect to buses, bank accounts, NFC readers, real payment gateways, cloud identity, a shared database or official transit operators. Top-ups, fare processing, offline sync, approvals and settlement status are simulated locally. A demo refund changes the local ledger and restores a demo card balance; no money is transferred.

Passenger accounts and records are specific to one browser/device. Demo staff credentials are displayed on the sign-in screen. Do not reuse passwords or enter real personal/payment information.

## Photography credits
The visual gallery loads linked travel photography from Agra Sri Lanka, Travel Nomad and Ceylon Tourist. Source pages are linked in the application.

## Quality checks
The Settings screen includes a local data-integrity check for routes, cards, ledger references, amounts, offline queue, duty assignments, open shifts, refund links and passenger account uniqueness. It is not a penetration test, payment certification or production-readiness assessment.
