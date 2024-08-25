[[Services]] > Mutations
---

## Methods
| Method | Path |
| --- | --- |
| GET | [`/mutations/<iban>`](#get-mutationsiban-search) (search) |
| GET | [`/mutations/<iban>`](#get-mutationsiban-refresh) (refresh) |

## GET /mutations/&lt;iban&gt; (search)
| :information_source: Service version: v3 |
| --- |

This method returns mutations of the given bank account.

There are two ways to call this method. This is the standard way.

| Param | Description |
| --- | --- |
| pageSize | Page size (up to 20) |
| includeActions | `BASIC` |
| lastMutationKey | Last mutation key (optional) |
| mostRecentMutationKey | Most recent mutation key (optional) |
| searchText | Search text (optional) |
| amountFrom | Minimum amount (optional) |
| amountTo | Maximum amount (optional) |
| cdIndicatorAmountFrom | `CREDIT` / `DEBIT` (optional) |
| cdIndicatorAmountTo | `CREDIT` / `DEBIT` (optional) |
| bookDateFrom | Book date from (optional) |
| bookDateTo | Book date to (optional) |

On success, this method returns the following response:

| Field | Description |
| --- | --- |
| mutationsList | [Mutations list](#mutations-list) |

### Mutations List
| Field | Description |
| --- | --- |
| clearCacheIndicator | Clear cache indicator (bool) |
| lastMutationKey | Last mutation key |
| mutations | List of [mutation objects](#mutation-object) |

### Mutation Object
| Field | Description |
| --- | --- |
| actions | List of [actions](#action) |
| mutation | [Mutation](#mutation) |

### Mutation
| Field | Description |
| --- | --- |
| amount | Amount |
| balanceAfterMutation | Balance after mutation |
| accountNumber | Account number |
| accountNumberType | Account type |
| counterAccountName | Counter account name |
| counterAccountNumber | Counter account number |
| counterAccountType | Counter account type |
| currencyIsoCode | Currency iso code |
| debitCredit | `DEBIT` / `CREDIT` |
| descriptionLines | List of strings |
| indicatorDigitalInvoice | Boolean |
| mutationCode | [Mutation code](#mutation-code) |
| paymentStatus | `DEFAULT` / `INITIAL` / `APPROVED` / `PENDING` / `REJECTED` |
| statusTimestamp | Status timestamp (in milliseconds) |
| transactionDate | Transaction date (timestamp in milliseconds) |
| valueDate | Value date (timestamp in milliseconds) |
| bookDate | Book date (timestamp in milliseconds) |
| transactionTimestamp | Transaction timestamp (string) |

### Action
| Field | Description |
| --- | --- |
| name | Name |
| userActionIndicator | User action indicator |

## GET /mutations/&lt;iban&gt; (refresh)
| :information_source: Service version: v3 |
| --- |

| Param | Description |
| --- | --- |
| view | `REFRESH` |
| sourceInquiryNumbers | Source inquiry numbers |

Response on success:

| Field | Description |
| --- | --- |
| mutationsList | [Mutations list](#mutations-list) |

## Mutation Codes
| Value | Name | Description |
| --- | --- | --- |
| `247` | `SDD_MUTATION_CODE` | Direct debit |
| `249` | `SDD_B2B_MUTATION_CODE` | Direct debit (B2B) |
| `361` | `MFG_MUTATION_WITHDRAWAL` | |
| `363` | `MFG_MUTATION_DEPOSIT` | Cash deposit |
| `369` | `BEA_MUTATION_CODE_1` | Payment terminal (abroad) |
| `397` | | Investment fee |
| `411` | | Periodic transfer |
| `426` | `BEA_MUTATION_CODE_2` | Payment terminal |
| `445` | | Cash withdrawal |
| `526` | | Account fee |
| `529` | `CASH_BACK_MUTATION` | |
| `591` | | Interest |
| `654` | `INBOUND_TRANSFER` | Inbound transfer |
| `656` | | Inbound transfer |
| `658` | `OUTBOUND_TRANSFER` | Outbound transfer |
| `788` | | Transfer cost (international) |
| `792` | | Inbound transfer (international) |
| `808` | | Guided investment deposit |
| `838` | | Investment order (purchase) |
| `944` | | iDEAL payment |