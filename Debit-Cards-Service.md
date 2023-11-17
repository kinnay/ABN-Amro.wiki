[[Services]] > Debit Cards
---

## Methods
| Method | Path |
| --- | --- |
| GET | [`/debitcards`](#get-debitcards) |
| GET | `/debitcards/<key>` |
| POST | `/debitcards/<key>/geoprofilesettingsupdaterequest` |
| POST | `/debitcards/<key>/limitsettingscancellationrequest` |
| POST | `/debitcards/<key>/limitsettingsupdaterequest` |
| GET | `/debitcards/<key>/unavailableBookingDays` |
| POST | `/ssr/debitcardservicerequests` |
| GET | `/ssr/debitcardservicerequests` |
| PUT | `/ssr/debitcardservicerequests/<key>` |
| POST | `/ssr/debitcardservicerequests/<key>/actions` |
| GET | `/ssr/runningprocesses` |

## GET /debitcards
This method lists the debit cards that are associated to the active account.

Response on success:

| Field | Description |
| --- | --- |
| debitcardList | Debit card list |