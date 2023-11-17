[[Services]] > Authorization
---

Most services require the user to be authorized. This can be done with the authorization service. The [`/session/loginchallenge`](#get-sessionloginchallenge) method provides a challenge and a session cookie. If the client solves the challenge successfully, with [`/session/loginresponse`](#put-sessionloginresponse), the session becomes authorized and the user can call other services.

The challenge calculation is explained [here](Authorization-Challenge).

## Methods
| Method | Path |
| --- | --- |
| DELETE | [`/session`](#delete-session) |
| GET | [`/session/loginchallenge`](#get-sessionloginchallenge) |
| PUT | [`/session/loginresponse`](#put-sessionloginresponse) |
| GET | [`/session/sessionhandoverchallenge`](#get-sessionsessionhandoverchallenge) |
| POST | `/usertokens/session/scenariochallenge` |
| POST | `/usertokens/session/scenarioresponse` |
| POST | `/usertokens/session/scenariosigningmethod` |

## DELETE /session
Deletes the currently active session.

## GET /session/loginchallenge
| :information_source: Service version: v2 |
| --- |

Requests a new login challenge.

| Param | Description |
| --- | --- |
| accountNumber | Part of IBAN after bank code | 
| cardNumber | Card number |
| accessToolUsage | [Access tool usage](Authorization-Challenge) |
| boundDeviceIndexNumber | Bound device index number (only present on `BOUNDDEVICE_*`) |

Response on success:

| Field | Description |
| --- | --- |
| loginChallenge | [Login challenge](#login-challenge) |

### Login Challenge
| Field | Description |
| --- | --- |
| attemptsLeft | Number of attempts left |
| challenge | Challenge (hex) |
| challengeDeviceDetails | Details (e.g. `/schemes/ATT_5_55/CH_1`) |
| challengeHandle | Challenge handle |
| userId | User id |

## PUT /session/loginresponse
| :information_source: Service version: v4 |
| --- |

Answers a challenge that was obtained with [`/session/loginchallenge`](#get-sessionloginchallenge).

| Field | Description |
| --- | --- |
| accountNumber | Part of IBAN after bank code |
| cardNumber | Card number |
| challengeHandle | Challenge handle |
| response | Challenge response (hex) |
| accessToolUsage | [Access tool usage](Authorization-Challenge) |
| challengeDeviceDetails | Challenge device details |
| appId | `IPHONE_APP` / `ANDROID_APP` / `SIMPLE_BANKING` (web) |
| boundDeviceIndexNumber | 0 or bound device index number |
| isJailbrokenRooted | Boolean whether the device is jailbroken or rooted |
| isBound | Boolean whether the device is bound |
| imei | IMEI |
| telephoneNo | Phone number |

Response on success:

| Field | Description |
| --- | --- |
| session | [Session](#session) |

### Session
| Field | Description |
| --- | --- |
| connectionType | Connection type |
| deviceType | Device type |
| lastLogonDate | Last logon date (long) |
| representative | [Representative](#representative) |
| representedCustomer | Represented customer |
| selectedCustomer | Selected customer |

### Representative
| Field | Description |
| --- | --- |
| class | Representative class |
| reference | Reference |

## GET /session/sessionhandoverchallenge
| Param | Description |
| --- | --- |
| accessToolUsage | [Access tool usage](Authorization-Challenge) |

On success, this method returns the same response as [`/session/loginchallenge`](#get-sessionloginchallenge).