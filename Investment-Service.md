[[Services]] > Investment
---

| Method | Path |
| --- | --- |
| GET | `/country` |
| GET | [`/depot/<key>/positions`](#get-depotkeypositions) |
| GET | `/fminstruments/<key>/quote` |
| GET | `/fminstruments/bonds` |
| GET | `/fminstruments/countrycodes` |
| GET | `/fminstruments/funds` |
| GET | `/fminstruments/funds/<key>/brokeragecutoffdatetimes` |
| GET | `/fminstruments/options` |
| GET | `/fminstruments/options/series` |
| GET | [`/fminstruments/stocks`](#get-fminstrumentsstocks) |
| GET | `/investmentorders/<key>/orders` |
| POST | `/investmentorders/bonds` |
| POST | `/investmentorders/cancel` |
| POST | `/investmentorders/funds` |
| POST | `/investmentorders/options` |
| POST | `/investmentorders/stocks` |
| GET | `/<language>/widgetcontent/rp/widgets/beleggenbasis/<name>.json` |

## GET /depot/&lt;key&gt;/positions
| :information_source: Service version: v2 |
| --- |

## GET /fminstruments/stocks
| :information_source: Service version: v2 |
| --- |

| Param | Description |
| --- | --- |
| countryCode | Country code |
| isinCode | Isin code |
| name | Analytics event name |
| indicationOnlineTradableOnly | Indication online tradable only |
| maxResult | Max result |