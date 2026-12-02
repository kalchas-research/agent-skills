# Limits and errors

Source: LSEG Data Library for Python, "Usage and Limits Guideline." Published values are dated examples and can differ by session, contract, entitlement, product variant, and provider. Re-check the live guideline before production sizing.

## Published Workspace limits

| Limit | Published value | Scope |
|---|---:|---|
| Requests per second | 5 | Aggregated across applications connected to one Workspace instance |
| Response volume per minute | 50 MB | Same aggregate scope |
| Requests per day | 10,000 | Same aggregate scope |
| Response volume per day | 5 GB | Same aggregate scope |
| `news.get_headlines` history | 15 months (use Search with `archived` in v2.1.0+ for older news when entitled) | Guideline dated 2024-04-14 |
| `news.get_story` | 1 story/request | Guideline dated 2019-10-10 |
| `get_data` datapoints/request | No stated enforced datapoint limit; server timeout around 300 seconds | Still subject to other limits |
| `get_history` datapoints/request | No stated enforced limit | Still subject to other limits |
| Symbol conversion | No stated enforced limit | Guideline dated 2019-10-10 |

Do not transfer these Workspace figures to platform sessions without verification.

Important request-counting behaviors on Desktop sessions:

- **Per-RIC multiplication in `get_history`**: For non-`TR.*` real-time fields, `ld.get_history` routes to the Historical Pricing API, which supports **1 RIC per HTTP request**. Passing 300 RICs in one `get_history` call consumes 300 requests toward the 10,000/day quota, whereas `TR.*` fundamental/reference requests batch multiple RICs in a single call.
- **UDF async polling**: Under the default Desktop UDF DataGrid backend (`DataGrid_StandardAsync`), slow requests return a ticket and poll until ready; poll requests can count toward rate limits.

## Checking remaining quota (Desktop)

When connected to a Desktop session, you can query the local Workspace API proxy throttling endpoint to inspect live limits and remaining budget before hitting `429`:

```text
GET http://localhost:9001/api/throttling/limits
```

The JSON response exposes `daily_request_max`, `daily_request_remaining`, `request_max`, `request_remaining`, `request_period`, `daily_volume_max`, `daily_volume_remaining`, `volume_max`, `volume_remaining`, and `volume_period`. For deeper troubleshooting, Workspace debug logs record limiter entries under `[DEBUG] DP Client::Limiter` in `node-sxs*.log`.

## Failure taxonomy

| Signal | Meaning | Action |
|---|---|---|
| HTTP `429`, "Too many requests" | Call or volume throttling | Check remaining quota; respect wait metadata; bounded retry with jitter |
| HTTP `403`, Workspace API proxy not allowed | Account/product entitlement | Stop; report clearly; contact account owner/manager |
| `"Session quota is reached"` | Platform concurrent session limit reached | Close unused sessions or configure `signon_control=True` |
| HTTP `400`, backend error during overload | Platform infrastructure overload may be involved | Retry only if classified transient; bound attempts |
| Short response without error | Datapoint/result truncation | Compare requested vs returned coverage; split and re-request |
| Empty/null fields | Could be missing, inapplicable, not disclosed, or not entitled | Inspect response errors/metadata; never convert to zero |
| Authentication/config error | Invalid identity, secret, app key, or topology | Stop and fix; do not retry |

## Safe retry policy

1. Classify the failure before retrying.
2. Retry only transient throttle, timeout, connection, or overload failures.
3. Honor server-provided wait information when available.
4. Otherwise use exponential backoff with jitter, capped delay, and a small maximum attempt count.
5. Apply a shared limiter across callers using the same Workspace instance.
6. Surface final failure and partial coverage to the user.

Never silently swallow exceptions.

## Truncation detection

Datapoint limits may truncate without an exception. Validate dimensions explicitly:

- returned instruments versus requested instruments
- returned fields versus requested fields
- earliest/latest timestamp versus requested range
- expected pagination token or result count
- requested headline count and query window
- file sets/files across all pages

If incomplete, split along one controlled dimension:

1. smaller instrument batches
2. fewer fields
3. shorter date ranges
4. endpoint-supported pagination

Deduplicate boundaries after date-window splitting and retain each subrequest in lineage.

## Entitlements and licensing

- Content follows the Workspace variant and purchased add-ons.
- Historical depth, exchange coverage, news sources, and provider-specific rights can vary.
- Workspace credentials are for individual licensed use and must not be shared or used for unauthorized redistribution.
- Platform access requires the corresponding license.
- Successful authentication does not imply entitlement to every field or service.

## Production checks

- Central request/volume limiter per credential or Workspace instance
- Explicit request timeout
- Bounded retry policy by error category
- Completeness checks after every batched request
- Metrics for requests, bytes, latency, throttles, truncations, and entitlement errors
- Secret and payload redaction in logs
- Session/stream shutdown

Official guideline: https://developers.lseg.com/en/api-catalog/lseg-data-platform/lseg-data-library-for-python/documentation
