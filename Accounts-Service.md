[[Services]] > Accounts
---

This service provides information about your bank accounts, including payment accounts, saving accounts and investments.

## Methods
| Method | Path |
| --- | --- |
| GET | [`/contracts`](#get-contracts) |
| GET | `/accruedinterests/<account key>` |

## GET /contracts
| :information_source: Service version: v2 |
| --- |

| Param | Description |
| --- | --- |
| productGroups | [Product groups](#product-groups) (comma separated) |
| includeActionNames | Include action names |
| productBuildingBlocks | Product building blocks |
| includeActions | `BASIC` |
| excludeBlocked | `true` or `false` (optional) |
| excludeStatus | Exclude statuses |
| bcNumber | BC number |
| contractIds | Contract ids (optional) |

Response on success:

| Field | Description |
| --- | --- |
| contractList | List of [contract objects](#contract-object) |

### Contract Object
| Field | Description |
| --- | --- |
| contract | [Contract](#contract) |

### Contract
| Field | Description |
| --- | --- |
| accountNumber | Account number |
| actions | List of [actions](#action) |
| balance | [Balance](#balance)
| contractNumber | Contract number |
| customer | [Customer](#customer) |
| id | Id |
| isBlocked | Is blocked |
| product | [Product](#product) |
| status | Status |

### Action
| Field | Description |
| --- | --- |
| name | Name |

### Balance
| Field | Description |
| --- | --- |
| amount | Amount |
| currencyCode | Currency code |

### Customer
| Field | Description |
| --- | --- |
| bcNumber | BC number |
| interpayName | Interpay name |

### Product
| Field | Description |
| --- | --- |
| buildingBlockId | Building block id |
| id | Id |
| name | Name |
| productGroup | [Product group](#product-groups) |
| resourceType | Resource type |
| transferOptions | List of strings |

## Product Groups
| Product group |
| --- |
| PAYMENT_ACCOUNTS |
| SAVINGS_ACCOUNTS |
| GARNISHMENT_ACCOUNTS |
| VARIABLE_SAVINGS_TOR_FLAT |
| VARIABLE_SAVINGS_TOR_BONUS |
| INVESTMENTS |
| PROFILE_FUND_SETTINGS |
| CREDITS_MAHUKO_REVOLVING |
| CREDITS_ACBS |
| CREDITS_MAHUKO_NON_REVOLVING_AAB |
| CREDIT_CARDS_PRIVATE_AND_RETAIL |
| PAYMENT_SERVICES |
| MORTGAGE |