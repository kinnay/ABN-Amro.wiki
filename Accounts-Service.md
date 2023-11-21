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
| resourceType | `Contract` / `Account` |
| id | Contract id |
| accountNumber | Account number (IBAN) |
| contractNumber | Contract number |
| chid | Unknown |
| concerning | Unknown (empty string) |
| isBlocked | Boolean whether the contract is blocked |
| status | `ACTIVE` / `EXPIRED` |
| balance | [Balance](#balance)
| product | [Product](#product) |
| customer | [Customer](#customer) |
| actions | List of [actions](#action) |
| sequenceNumber | Unknown |
| parentContract | [Parent contract](#parent-contract) |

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
| appearanceType | Unknown |
| bcNumber | Business contact number |
| interpayName | Customer name |

### Product
| Field | Description |
| --- | --- |
| resourceType | `Product` / `AccountProduct` |
| id | Product id |
| buildingBlockId | Building block id |
| name | Name |
| productGroup | [Product group](#product-groups)
| accountType | Account type |
| transferOptions | List of strings |
| creditAccount | Boolean |

### Parent Contract
| Field | Description |
| --- | --- |
| id | Parent contract id (usually empty string) |

### Example
```json
{
  "contractList": [
    {
      "contract": {
        "resourceType": "Contract",
        "id": "101_1235180208",
        "contractNumber": "1235180208",
        "chid": "FAG419597",
        "concerning": "",
        "isBlocked": false,
        "status": "ACTIVE",
        "product": {
          "resourceType": "Product",
          "id": 1,
          "buildingBlockId": 101,
          "name": "Overeenkomst Toegang",
          "productGroup": "PAYMENT_SERVICES",
          "creditAccount": false
        },
        "customer": {
          "appearanceType": "PERSON",
          "bcNumber": 125882893,
          "interpayName": "E ROZENHART"
        },
        "sequenceNumber": 0,
        "parentContract": {
          "id": ""
        }
      }
    },
    {
      "contract": {
        "accountNumber": "NL04ABNA0562813888",
        "resourceType": "Account",
        "id": "5_562813888",
        "contractNumber": "562813888",
        "chid": "JDB102140",
        "concerning": "",
        "isBlocked": false,
        "status": "ACTIVE",
        "balance": {
          "amount": 6751.79,
          "currencyCode": "EUR"
        },
        "product": {
          "resourceType": "AccountProduct",
          "id": 423,
          "buildingBlockId": 5,
          "name": "Studentenrekening",
          "productGroup": "PAYMENT_ACCOUNTS",
          "accountType": "CURRENT_ACCOUNT",
          "transferOptions": [
            "TRANSFER_DEBIT",
            "URGENT_TRANSFER_DEBIT",
            "ACCEPT_GIRO_DEBIT",
            "DIRECT_DEBIT",
            "INTERNATIONAL_TRANSFER_DEBIT"
          ],
          "creditAccount": false
        },
        "customer": {
          "appearanceType": "PERSON",
          "bcNumber": 125882893,
          "interpayName": "E ROZENHART"
        },
        "actions": [
            {"name": "SIGN_DOMESTIC_PAYMENTS"},
            {"name": "VIEW_PAYMENTS"},
            {"name": "MANAGE_DOMESTIC_PAYMENTS"}
        ]
        "sequenceNumber": 0,
        "parentContract": {
          "id": ""
        }
      }
    },
    {
      "contract": {
        "accountNumber": "NL74ABNA0627424817",
        "resourceType": "Account",
        "id": "5_627424817",
        "contractNumber": "627424817",
        "chid": "KMT096561",
        "concerning": "",
        "isBlocked": false,
        "status": "ACTIVE",
        "balance": {
          "amount": 21941.49,
          "currencyCode": "EUR"
        },
        "product": {
          "resourceType": "AccountProduct",
          "id": 3621,
          "buildingBlockId": 5,
          "name": "Direct Sparen",
          "productGroup": "SAVINGS_ACCOUNTS",
          "accountType": "CURRENT_ACCOUNT",
          "transferOptions": [
            "LIMITED_TRANSFER_DEBIT"
          ],
          "creditAccount": false
        },
        "customer": {
          "appearanceType": "PERSON",
          "bcNumber": 125882893,
          "interpayName": "E ROZENHART"
        },
        "actions": [
            {"name": "SIGN_DOMESTIC_PAYMENTS"},
            {"name": "VIEW_PAYMENTS"},
            {"name": "MANAGE_DOMESTIC_PAYMENTS"}
        ]
        "sequenceNumber": 0,
        "parentContract": {
          "id": ""
        }
      }
    }
  ]
}
```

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