Welcome! This wiki describes the API that is used by ABN AMRO applications.

The API is provided at https://www.abnamro.nl, and is used by both the website and mobile apps. The request and response body are JSON-encoded.

This page explains general concepts about the API. For more specific information, visit the page that contains the [list of services](Services).

* [Mobile app user agent](#mobile-app-user-agent)

### Mobile App User Agent
The user agent of mobile applications is formatted as follows (including the brackets):

`[App name]/[App version] [Brand name]/[Model name] [Platform name]/[Release name] [Installation id] [Account number] [Card number]`

| Field | Description |
| --- | --- |
| App name | `Bankieren` |
| App version | App version (e.g. `12.44`) |
| Brand name | `Apple` / `Samsung` / etc. |
| Model name | E.g. `iPhone14,6` |
| Platform name | `iOS` / `Android` |
| Release name | OS version (e.g. `16.0.1`) |
| Installation id | UUID that is generated once per app installation |
| Account number | Part of IBAN behind bank code (empty until the session is [authorized](Authorization-Service)) |
| Card number | Bank card number (empty until the session is [authorized](Authorization-Service)) |