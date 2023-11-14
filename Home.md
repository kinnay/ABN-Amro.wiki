## `GET /session/loginchallenge`

| Param | Description |
| --- | --- |
| accountNumber | Part of IBAN after bank code | 
| cardNumber | Card number |
| accessToolUsage | [Access tool usage](#access-tool-usage) |
| boundDeviceIndexNumber | Bound device index number (only present on `BOUNDDEVICE_*`) |

## `PUT /session/respondchallenge`
| Field | Description |
| --- | --- |
| accountNumber | Part of IBAN after bank code |
| cardNumber | Card number |
| challengeHandle | Challenge handle |
| response | Challenge response (hex) |
| accessToolUsage | [Access tool usage](#access-tool-usage) |
| challengeDeviceDetails | Challenge device details |
| appId | `IPHONE_APP` or `ANDROID_APP` |
| boundDeviceIndexNumber | 0 or bound device index number |
| isJailbrokenRooted | Boolean whether the device is jailbroken or rooted |
| isBound | Boolean whether the device is bound |
| imei | IMEI |
| telephoneNo | Phone number |

## Access Tool Usage
| Type | Description |
| --- | --- |
| `EDENTIFIER1` | |
| `EDENTIFIER2_UNCONNECTED` | |
| `SOFTTOKEN` | |
| `BOUNDDEVICE_USERPIN` | |
| `BOUNDDEVICE_TOUCHIDPIN` | |
| `SESSION_HANDOVER` | |