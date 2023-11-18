[[Services]] > App Compatibility
---

This service is used at startup to check whether an update is required.

## Methods

| Method | Path |
| --- | --- |
| GET | [`/appcompatibilities`](#get-appcompatibilities) |

## GET /appcompatibilities
| Param | Description |
| --- | --- |
| appName | `MobielBankieren` |
| appVersion | App version (e.g. `12.44`) |
| platform | `Android` / `iOS` |
| osVersion | OS version (e.g. `17.1.1`) |

Response on success:

| Field | Description |
| --- | --- |
| appCompatibilityStatus | [App compatibility status](#app-compatibility-status) |

### App Compatibility Status
| Field | Description |
| --- | --- |
| status | `ACCEPTED` / `DEPRECATED` / `REJECTED` |
| message | `APP_AND_DEVICE_REJECTED` / `APP_REJECTED` / `DEVICE_REJECTED` / `APP_AND_DEVICE_DEPRECATED` / `APP_DEPRECATED` / `DEVICE_DEPRECATED` / `APP_AND_DEVICE_ACCEPTED` |