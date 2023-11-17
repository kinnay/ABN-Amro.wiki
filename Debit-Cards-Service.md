[[Services]] > Debit Cards
---

## Methods
| Method | Path |
| --- | --- |
| GET | [`/debitcards`](#get-debitcards) |
| GET | [`/debitcards/<key>`](#get-debitcardskey) |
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
| debitcardList | [Debit card list](#debit-card-list) |

### Debit Card List
| Field | Description |
| --- | --- |
| debitcards | List of [debit card objects](#debit-card-object) |
| totalNumberOfElements | Number of debit cards |

### Debit Card Object
| Field | Description |
| --- | --- |
| debitcard | [Debit card](#debit-card) |

### Debit Card
| Field | Description |
| --- | --- |
| id | [Debit card id](#debit-card-id) |
| cardStatus | `ACTIVE` / `INACTIVE` / `BLOCKED` / `EXPIRED` |
| productCode | Product code |
| cardOwnerName | Card owner name |
| isATMLimitChangeAllowed | Is ATM limit change allowed |
| isPOSLimitChangeAllowed | Is POS limit change allowed |
| isGeoProfileChangeAllowed | Is geo profile change allowed |
| isATMLimitUpdateInProgress | Is ATM limit update in progress |
| isPOSLimitUpdateInProgress | Is POS limit update in progress |
| isGeoProfileUpdateInProgress | Is geo profile update in progress |
| isManageLimitAuthorised | Is manage limit authorised |
| isManageGeoProfileAuthorised | Is manage geo profile authorised |
| atmLimit | ATM [limit](#limit) | ATM limit |
| futureAtmLimit | Future ATM [limit](#limit) | Future ATM limit |
| posLimit | POS [limit](#limit) |
| futurePosLimit | Future POS [limit](#limit) |
| geoProfile | [Geo profile](#geo-profile) |
| futureGeoProfile | Future [geo profile](#geo-profile) |
| lastMutationDate | Last mutation date |
| validationData | [Validation data](#validation-data) |
| productName | Product name |
| lastReissueDate | Last reissue date |
| lastBlockDate | Last block date |

### Debit Card ID
| Field | Description |
| --- | --- |
| accountNumber | Account number |
| cardNumber | Card number |
| ibanNumber | IBAN |

### Validation Data
| Field | Description |
| --- | --- |
| maximumATMLimit | Maximum ATM [limit](#limit-object) |
| maximumPOSLimit | Maximum POS [limit](#limit-object) |
| minimumATMLimit | Minimum ATM [limit](#limit-object) |
| minimumPOSLimit | Minimum POS [limit](#limit-object) |
| validGeoProfileTypes | List of geo profile types (`EUROPE` / `WORLD`) |

### Limit
| Field | Description |
| --- | --- |
| duration | [Duration](#duration) |
| limit | [Limit object](#limit-object) |

### Limit Object
| Field | Description |
| --- | --- |
| amount | Amount |
| currencyCode | Currency code |

### Geo Profile
| Field | Description |
| --- | --- |
| geoProfile | `EUROPE` / `WORLD` |
| duration | [Duration](#duration) |

### Duration
| Field | Description |
| --- | --- |
| startDate | Start date (only present if duration is temporary) |
| endDate | End date (only present if duration is temporary) |
| type | `PERMANENT` / `TEMPORARY` |

## GET /debitcards/&lt;key&gt;
This method returns information about a specific debit card. The key is formatted as follows: `<account number>;<card number>`.

On success, this method returns a [debit card object](#debit-card-object).