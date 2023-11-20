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
| includeActions | `BASIC` |
| includeActionNames | Include [action names](#action-names) (comma separated) |
| excludeBlocked | `true` or `false` |
| excludeStatus | Exclude statuses |
| bcNumber | Business contact number |
| contractIds | Contract ids |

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