Welcome! This wiki describes the API that is used by ABN AMRO applications.

The API is provided at https://www.abnamro.nl, and is used by both the website and mobile apps. The request and response body are JSON-encoded.

This page explains general concepts about the API. For more specific information, visit the page that contains the [list of services](Services).

* [Mobile app user agent](#mobile-app-user-agent)

### Mobile App User Agent
The user agent of mobile applications is formatted as follows (including the brackets):

`[App name]/[App version] [Brand name]/[Model name] [Platform name]/[Relese name] [Device id] [Account number] [Card number]`

| Field | Description |
| --- | --- |
| App name | `Bankieren` |
| App version | App version (e.g. `12.44`) |
...