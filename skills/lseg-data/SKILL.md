---
name: lseg-data
version: 1.0.0
description: |
  Expert guidance for the LSEG Data Library for Python (lseg-data 2.x). Use for
  LSEG Data API, Workspace or platform sessions (OAuth2 v1/v2), RICs, TR.*
  fields, get_data, get_history, pricing streams, news, search, symbology, ESG,
  ownership, estimates, IPA analytics, custom instruments, Tradefeedr, endpoint
  requests, and Client File Store.
user-invocable: false
disable-model-invocation: false
---

# LSEG Data

Use the highest layer that solves the task cleanly. Start with Access, then escalate only when the task needs lifecycle control, async/event-driven APIs, raw endpoints, or bulk delivery.

## Hard rules

1. Never invent a field code, RIC, parameter, enum, session name, entitlement, or response shape. Check the installed package version and current official reference/examples.
2. Separate identifier resolution, field selection, retrieval, and interpretation. An HTTP success does not prove complete or correctly scoped data.
3. Preserve requested universe, fields, parameters, timestamps, currency, scale, adjustments, and session type with the result.
4. Treat missing, not entitled, truncated, and failed as distinct states. Never turn any of them into zero.
5. Never hardcode credentials or print config files containing secrets.
6. Always close sessions and streams. Use bounded retries with jitter only for transient throttling or overload, never for authentication, permission, entitlement, or validation failures.

For market-data discovery, use the Data Guide's model: resolve RICs, pages/chains/tiles, and real-time FIDs deliberately. `TR.*` Fundamental & Reference fields are a separate field family. Do not treat a display label as an API field code.

Check the installed version before version-sensitive work (as of `lseg-data` 2.1.1, runtime constraints are `Python >=3.9`, `pandas >=2.0, <3.0`, `httpx <0.28`, `httpcore <1.1.0`; install in an isolated virtual environment):

```bash
python -c "from importlib.metadata import version; print(version('lseg-data'))"
```

## Configuration quickstart

`lseg-data.config.json` may be beside the script/notebook, in the user folder, or in the directory named by `LD_LIB_CONFIG_PATH` (with `LDPLIB_ENV_DIR` for environment overrides).

```json
{
  "sessions": {
    "default": "platform.ldp",
    "platform": {
      "ldp": {
        "app-key": "${LSEG_APP_KEY}",
        "username": "${LSEG_LDP_USERNAME}",
        "password": "${LSEG_LDP_PASSWORD}",
        "signon_control": true
      },
      "ldpv2": {
        "client_id": "${LSEG_CLIENT_ID}",
        "client_secret": "${LSEG_CLIENT_SECRET}",
        "signon_control": true,
        "app-key": ""
      }
    },
    "desktop": {
      "workspace": {
        "app-key": "${LSEG_APP_KEY}"
      }
    }
  }
}
```

`${...}` is a secret-placeholder convention, not permission to assume expansion in every library version. Verify config loading in the installed version or resolve placeholders in the application before opening the session. In `lseg-data` 2.0+, Platform `signon_control` defaults to `false`; set it to `true` explicitly if you want single-session takeover to avoid session-quota errors.

| Mode | Use when | Requirements | Data route |
|---|---|---|---|
| `desktop.workspace` | Code runs beside LSEG Workspace or CodeBook (Eikon Desktop was retired 30 June 2025) | Workspace app running locally, app key, user entitlement | Through local desktop API proxy |
| `platform.ldp` | Server, unattended, or direct cloud access (OAuth2 v1 Password Grant) | Platform license, app key, user/machine ID and password | Direct to LSEG Data Platform |
| `platform.ldpv2` | Server or RTO access using Service ID (OAuth2 v2 Client Credentials) | Platform/RTO license, `client_id` (Service ID) and `client_secret` | Direct to LSEG Data Platform |
| `platform.deployed` | Local Real-Time Distribution System (RTDS) | Host/port and DACS details | Streaming locally; optionally non-streaming via LDP |

Open and close:

```python
import lseg.data as ld

ld.open_session()
try:
    data = ld.get_data(universe=["LSEG.L"], fields=["TR.Revenue"])
finally:
    ld.close_session()
```

Read [configuration.md](reference/configuration.md) for config keys, named/programmatic sessions, and topology.

## Layer map

| Layer | Use it for | Escalation reference |
|---|---|---|
| Session | Authentication, topology, named/default sessions, state | [configuration.md](reference/configuration.md) |
| Access | Fast synchronous retrieval and discovery | [access-layer.md](reference/access-layer.md) |
| Content | Typed domain definitions, async calls, callbacks, streaming objects | [content-layer.md](reference/content-layer.md) |
| Delivery | Raw endpoint requests, OMM/RDP streams, bulk files | [delivery-layer.md](reference/delivery-layer.md) |

## Task router

| Task | Preferred API | Reference |
|---|---|---|
| Current pricing, fundamentals, reference data | `ld.get_data` | [Access: get_data](reference/access-layer.md#get_data) |
| Price/fundamental history, ticks, bars | `ld.get_history` | [Access: get_history](reference/access-layer.md#get_history) |
| Live fields or short in-memory recording | `ld.open_pricing_stream` | [Access: pricing stream](reference/access-layer.md#pricing-stream) |
| Headlines and stories | `ld.news.get_headlines`, `ld.news.get_story` | [Access: news](reference/access-layer.md#news) |
| Instrument/entity discovery | `ld.discovery.search` | [Access: search](reference/access-layer.md#search) |
| Symbol conversion | `ld.discovery.convert_symbols` | [Access: symbology](reference/access-layer.md#symbology) |
| Index/chain constituents, screeners, supply chain, futures | `Chain`, `Screener`, `Customers`, `Suppliers`, `Futures` | [Access: chains, screeners, and discovery helpers](reference/access-layer.md#chains-screeners-and-discovery-helpers) |
| Business dates/calendars | `ld.dates_and_calendars` | [Access: dates](reference/access-layer.md#dates-and-calendars) |
| FX algo analytics (Tradefeedr) | `ld.tradefeedr` / `content.tradefeedr` | [Access: Tradefeedr](reference/access-layer.md#tradefeedr) |
| Typed pricing/history/news/search | `lseg.data.content.*` | [Content](reference/content-layer.md) |
| ESG, ownership, estimates | Content domain definitions | [Content](reference/content-layer.md) |
| Custom instruments (formulas, baskets, UDC) | `content.custom_instruments` | [Content: custom instruments](reference/content-layer.md#custom-instruments) |
| Bonds, swaps, options, curves, surfaces | `content.ipa.*` | [Content: IPA](reference/content-layer.md#ipa-financial-contracts) |
| Raw LDP REST endpoint | `delivery.endpoint_request` | [Delivery](reference/delivery-layer.md#endpoint-request) |
| Low-level OMM/RDP stream | `delivery.omm_stream`, `delivery.rdp_stream` | [Delivery](reference/delivery-layer.md#streaming) |
| Bulk/CFS packages and downloads | `delivery.cfs` | [Delivery](reference/delivery-layer.md#client-file-store) |

## Limits at a glance

Published Workspace guidance lists 5 requests/second, 50 MB/minute, 10,000 requests/day, and 5 GB/day, aggregated across applications connected to one Workspace instance. Values are dated and contract-dependent, so verify current limits and entitlements. On a Desktop session, check live remaining quota via `http://localhost:9001/api/throttling/limits`. Note that `get_history` on non-`TR.*` real-time fields uses the Historical Pricing API at 1 RIC per HTTP request, while `TR.*` calls batch multiple RICs. A `429` is throttling, `403` is usually entitlement/proxy access, and oversized responses may be silently truncated.

Read [limits-and-errors.md](reference/limits-and-errors.md) before batching or production use.

## Official sources

- [General LSEG Data Guide](https://developers.lseg.com/content/dam/devportal/en_us/product-docs/lseg-data-guide/)
- [Usage and limits](https://developers.lseg.com/en/api-catalog/lseg-data-platform/lseg-data-library-for-python/documentation)
- [Release notes](https://developers.lseg.com/en/api-catalog/lseg-data-platform/lseg-data-library-for-python/documentation/what-is-new/release-notes)
- [Python reference guide](https://cdn.refinitiv.com/public/lseg-lib-python-doc/book/en/index.html) (some pages lag v2.0+ breaking changes; cross-check release notes and `help()` in the installed package)
- [Worked examples](https://github.com/LSEG-API-Samples/Example.DataLibrary.Python/tree/lseg-data-examples/Examples)
- [Installation guide](https://github.com/LSEG-API-Samples/Example.DataLibrary.Python.InstallationGuide)
- [Developer Community articles](https://developers.lseg.com/en/article-catalog)

Use the release notes, reference guide, and worked examples for API contracts, the Data Guide for instrument/content structure, the limits guideline for operational constraints, and current Developer Community articles only to fill a specific workflow gap.
