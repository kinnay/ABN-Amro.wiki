[[Services]] > Accounts
---

This service provides information about your bank accounts, including payment accounts, savings accounts and investments.

## Methods
| Method | Path |
| --- | --- |
| GET | [`/contracts`](#get-contracts) |
| GET | `/accruedinterests/<account key>` |

## GET /contracts
| :information_source: Service version: v2 |
| --- |

Returns your list of contracts, such as payment accounts, savings accounts and investments. All parameters are optional.

| Param | Description |
| --- | --- |
| productGroups | [Product group](#product-groups) filter (comma separated list) |
| productBuildingBlocks | Building block id filter (command separated list) |
| includeActions | If present, the response contains a list of actions that are allowed on this contract. Must be set to `BASIC`. Used together with `includeActionNames`. |
| includeActionNames | Specifies which [action names](#action-names) may be included in the response (comma separated list). Used together with `includeActions`. |
| excludeBlocked | `true` or `false` |
| excludeStatus | If present, excludes contracts with one of the given statuses from the response (comma separated list). May include `STATUS_ACTIVE`, `STATUS_INCOMPLETE`, `STATUS_QUOTATION` and `STATUS_EXPIRED` |
| bcNumber | If present, only contracts with the given business contact number are returned |
| contractIds | If present, only the specified contract ids are returned |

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
| name | [Name](#action-names) |

### Balance
| Field | Description |
| --- | --- |
| amount | Amount |
| currencyCode | Currency code |

### Customer
| Field | Description |
| --- | --- |
| bcNumber | Business contact number |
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

### Example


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

## Action Names
| Action name |
| --- |
| VIEW_PAYMENTS |
| MANAGE_DOMESTIC_PAYMENTS |
| SIGN_DOMESTIC_PAYMENTS |
| VIEW_WEALTH_OVERVIEW |
| VIEW_PORTFOLIO_OVERVIEW |
| MANAGE_INVESTMENT_ORDERS |
| MANAGE_OPTION_ORDERS |
| VIEW_ORDER_STATUS |
| VIEW_PROFILE_FUND_SETTINGS |