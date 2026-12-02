# Delivery layer

Use Delivery only when Access or Content cannot express the task. It exposes service-level endpoint, streaming, and bulk mechanisms, so the caller owns more validation and lifecycle work.

## Endpoint request

```python
import lseg.data as ld

request = ld.delivery.endpoint_request.Definition(
    url=endpoint_url,
    method=ld.delivery.endpoint_request.RequestMethod.GET,
    query_parameters={"universe": "IBM.N"},
)
response = request.get_data()
raw_payload = response.data.raw  # parsed payload; HTTP response metadata is on response.raw in v2.0+
```

Supported request construction in the official example includes:

- `query_parameters`
- `path_parameters` for URL placeholders
- `header_parameters`
- `body_parameters` with `RequestMethod.POST`

Use only documented LSEG endpoints. Do not build URLs, paths, headers, or body schemas from memory. Validate the raw response before normalization and retain request parameters in provenance.

## Streaming

### OMM stream

Market Price:

```python
from lseg.data.delivery import omm_stream

stream = omm_stream.Definition(
    name="EUR=",
    fields=["BID", "ASK", "OPEN_PRC", "HST_CLOSE", "TIMACT"],
    domain="MarketPrice",
).get_stream()

stream.on_refresh(on_refresh)
stream.on_update(on_update)
stream.on_status(on_status)
stream.on_error(on_error)
stream.open()
```

Market By Price uses `domain="MarketByPrice"` and may require an explicit service. Domain, service, name, and fields must match the connected real-time system and entitlements.

### RDP stream

```python
from lseg.data.delivery import rdp_stream

stream = rdp_stream.Definition(
    service=None,
    api="streaming.quantitative-analytics.endpoints.financial-contracts",
    universe=instrument_payload,
    parameters=None,
    extended_params=market_data_payload,
    view=requested_fields,
).get_stream()
```

The official example streams an IPA FX cross. Payload keys and views are endpoint contracts, not generic fields. Copy them only from current endpoint documentation.

### Lifecycle

Register all needed callbacks before `open()`. Handle refresh, update, status, and error separately. Bound queues/cache growth and close streams in `finally`.

## Client File Store

```python
import lseg.data.delivery.cfs as cfs

buckets = cfs.buckets.Definition().get_data()
file_sets = cfs.file_sets.Definition(
    bucket="bulk-ESG",
    page_size=10,
).get_data()
```

List files for a file set:

```python
files = cfs.files.Definition(file_set_id).get_data()
```

Download and extract:

```python
downloader = cfs.file_downloader.Definition(file_metadata).retrieve()
downloader.download()
downloader.extract()
```

The examples also cover:

- filtering file sets by `available_from` and `created_since`
- pagination using the returned skip token
- package metadata via `cfs.packages.Definition`
- Tick History files in the `history` bucket

Before downloading, check entitlement, filename, file size, target path, available disk, checksum/metadata when supplied, and archive extraction safety. Never extract untrusted paths over existing user files.

## Delivery checklist

1. Confirm Access/Content cannot satisfy the task.
2. Verify the exact endpoint/domain/bucket contract in current docs.
3. Make a minimal request and inspect the raw response/error.
4. Add pagination or streaming lifecycle handling.
5. Validate completeness and normalize at a typed adapter boundary.
6. Close streams, sessions, and file resources.

Source: official [Delivery notebooks `3.01` through `3.03`](https://github.com/LSEG-API-Samples/Example.DataLibrary.Python/tree/lseg-data-examples/Examples/3-Delivery).
