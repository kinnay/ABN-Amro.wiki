[[Services]] > [Authorization](Authorization-Service) > Login Challenge
---

The login challenge and response, which are used by the [authorization service](Authorization-Service), contain a bunch of values. Every value is encoded as follows:

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 1 | Field ID |
| 0x1 | 2 | Value size (N) |
| 0x2 | N | Value |

The values are concatenated. The last value always has field id 0 and an empty payload.

The challenge has the following fields:

| Field | Description |
| --- | --- |
| 2 | Unknown (8 bytes) |
| 3 | Unknown (4 bytes) |
| 4 | RSA modulus (256 bytes) |
| 5 | Public exponent (always 65537) |

To solve the challenge, the following data is encrypted with the public key of the challenge:

| Field | Description |
| --- | --- |
| 2 | Field 2 from the challenge |
| 3 | Field 3 from the challenge |
| 8 | User id |
| 9 | Password |