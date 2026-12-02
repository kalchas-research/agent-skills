# Access layer

Use Access for concise synchronous workflows. All examples assume an open session and `import lseg.data as ld`.

## get_data

Use for current pricing snapshots and Fundamental & Reference fields:

```python
df = ld.get_data(
    universe=["LSEG.L", "VOD.L"],
    fields=["BID", "ASK", "TR.Revenue"],
)
```

v2.0+ behavior to keep in mind (note that some pages in the online CDN reference book still show older v1 signatures):

- `fields` is **required** in `lseg-data` 2.0+.
- `use_field_names_in_headers` was **removed** in v2.0. Use `header_type` instead (`ld.HeaderType.TITLE` default, `ld.HeaderType.NAME`, or `ld.HeaderType.NAME_AND_TITLE`):

```python
df = ld.get_data(
    universe=["LSEG.L", "VOD.L"],
    fields=["TR.EV", "TR.EVToSales"],
    parameters={"SDate": "0CY", "Curn": "CAD"},
    header_type=ld.HeaderType.NAME,
)
```

Field-local parameters are also supported:

```python
df = ld.get_data(
    universe=["LSEG.L"],
    fields=["TR.PriceTargetMean(Source=ThomsonReuters)"],
)
```

Do not use `SDate`/`EDate` with `get_data` as a general time-series strategy. Official examples and LSEG support warn that this can cause row-alignment problems (especially across multi-date fields). Prefer `get_history`.

## get_history

Use for pricing or fundamental history:

```python
prices = ld.get_history(
    universe=["LSEG.L", "VOD.L"],
    fields=["BID", "ASK"],
    interval="1Y",
)

revenue = ld.get_history(
    universe=["LSEG.L", "VOD.L"],
    fields="TR.Revenue",
    interval="1Y",
    start="2015-01-01",
    end="2020-10-01",
)
```

Key arguments:

| Argument | Meaning |
|---|---|
| `universe` | One instrument or list |
| `fields` | One field or list (optional for pricing history) |
| `interval` | `tick`, `tas`, `taq`, `minute`/`1min`/`5min`/`10min`/`30min`/`60min`, `hourly`/`1h`, `daily`/`1d`/`1D`, `7D`/`7d`, `weekly`/`1W`, `monthly`/`1M`, `quarterly`/`3M`/`6M`, `yearly`/`1Y` |
| `start`, `end` | ISO 8601 string, `date`, `datetime`, or `timedelta`; use UTC for timestamps |
| `adjustments` | Pricing correction/corporate-action/qualifier behavior (`exchangeCorrection`, `manualCorrection`, `CCH`, `CRE`, `RTS`, `RPO`, `unadjusted`, `qualifiers`); ignored for `TR.*` fields |
| `count` | Maximum returned observations (1 to 10,000); applies only to pricing fields |
| `parameters` | Global `key=value` string or dict; applies only to `TR.*` fields |
| `header_type` | `ld.HeaderType.TITLE` (default), `ld.HeaderType.NAME`, or `ld.HeaderType.NAME_AND_TITLE` |

Tick retrieval and resampling:

```python
ticks = ld.get_history(
    universe="GOOG.O",
    fields=["BID", "ASK"],
    interval="tick",
    count=2000,
)
bars = ticks.ohlc("5s")
```

For non-`TR.*` pricing fields, `get_history` routes through the Historical Pricing API, which accepts **1 RIC per HTTP request** (requesting 300 RICs consumes 300 requests toward Desktop quotas), whereas `TR.*` fundamental/reference requests batch multiple RICs in one call. Verify that the returned universe and requested date span are complete; some datapoint limits truncate rather than raise.

## Pricing stream

Open with a callback:

```python
stream = ld.open_pricing_stream(
    universe=["GBP=", "EUR=", "JPY="],
    fields=["BID", "ASK"],
    on_data=display_data,
)
```

Record ticks or periodic snapshots:

```python
stream.recorder.record(frequency="tick")
# ...
stream.recorder.stop()
history = stream.recorder.get_history()
stream.close()
```

The example also uses `frequency="2s", duration="10s"`. Bound recording duration and memory in production.

## News

```python
from datetime import timedelta

headlines = ld.news.get_headlines(
    "LSEG.L",
    start="20.03.2021",
    end=timedelta(days=-4),
    count=3,
)

story = ld.news.get_story(
    "urn:newsml:...",
    format=ld.news.Format.TEXT,
)
```

Use the returned story identifier exactly. Published guidance lists one story per `get_story` request and a 15-month headline-history depth on the standard news headlines endpoint; in `lseg-data` 2.1.0+, Search requests support the `archived` parameter to pull news older than 15 months when entitled, and Content-layer `Headlines`/`Stories` responses expose `metadata`.

## Search

Free-text discovery:

```python
results = ld.discovery.search("IBM Bonds")
```

Structured search:

```python
results = ld.discovery.search(
    view=ld.discovery.Views.GOV_CORP_INSTRUMENTS,
    select="ISIN,RIC,IssueDate,Currency,CouponRate,MaturityDate",
    filter="IssuerTicker eq 'IBM' and IsActive eq true and AssetStatus ne 'MAT'",
)
```

Use `view`, `query`, `filter`, `select`, `order_by`, `top`, `skip`, `boost`, `group_by`, `group_count`, and `navigators` only as documented for the selected view. Search metadata and lookup are Content-layer capabilities. Search templates may be configured and loaded with `ld.load_config`; use the built-in `lseg.data.discovery.search_templates` objects when available in the installed version.

## Symbology

Convert between identifier families directly in the Access layer:

```python
from lseg.data.discovery import convert_symbols, SymbolTypes

df = convert_symbols(
    symbols=["IBM", "LSEG", "MSFT", "AAPL"],
    from_symbol_type=SymbolTypes.TICKER_SYMBOL,
    to_symbol_types=[SymbolTypes.RIC, SymbolTypes.OA_PERM_ID],
    preferred_country_code="USA",
)
```

Available `SymbolTypes` include `CUSIP`, `ISIN`, `LIPPER_ID`, `OA_PERM_ID`, `RIC`, `SEDOL`, and `TICKER_SYMBOL` (verify additional filters such as `AssetClass`, `AssetState`, and `CountryCode` in the installed version).

## Chains, screeners, and discovery helpers

```python
from lseg.data.discovery import Chain, Screener

constituents = Chain("0#.FCHI")
screen = Screener("U(IN(indices(...))), ...")

chain_data = ld.get_data(constituents, ["TR.CommonName"])
stream = ld.open_pricing_stream(constituents, ["BID", "ASK"])
```

A chain RIC and a Screener expression have different semantics. Do not invent either. Obtain screener expressions from Workspace/official tooling and preserve them with the request.

Additional discovery universe helpers added in `lseg-data` 2.x (check `help(...)` in the installed version for exact parameters):

- `ld.discovery.Customers` and `ld.discovery.Suppliers` (v2.0): value-chain customer/supplier discovery
- `ld.discovery.Futures` (v2.1.0): Future RIC discovery

## Dates and calendars

Available tasks:

```python
next_date = ld.dates_and_calendars.add_periods(
    start_date="2014-01-01",
    period="1Y",
    calendars=["BAR", "KOR"],
    date_moving_convention="NextBusinessDay",
    end_of_month_convention="Last28",
)

holidays = ld.dates_and_calendars.holidays(
    start_date="2023-01-01",
    end_date="2023-12-31",
    calendars=["USA", "FRA"],
)

is_open = ld.dates_and_calendars.is_working_day(
    date="2025-01-01",
    calendars=["FRA"],
)
```

Also use `count_periods` and `date_schedule` for business-day counts and schedules. Calendar codes and conventions must come from official metadata.

## Tradefeedr

Added in `lseg-data` 2.1.0 for entitled FX algo execution analytics under `ld.tradefeedr`:

- `ld.tradefeedr.get_fx_algo_parent_orders(...)`
- `ld.tradefeedr.get_fx_algo_pre_trade_forecast(...)`

Use `lseg.data.content.tradefeedr` (`ParentOrderDefinition`, `PreTradeForecastDefinition`) for typed Content-layer definitions or `delivery.endpoint_request` for other documented `tradefeedr/v1/...` endpoints.

## Escalate when

- Need async, callback, closure, cache, or response/error objects: use Content.
- Need raw REST payloads, low-level streams, or bulk packages: use Delivery.
- Need explicit session topology/default control: use Session.

Source: official [Access notebooks `EX-1.01.01` through `EX-1.01.09`](https://github.com/LSEG-API-Samples/Example.DataLibrary.Python/tree/lseg-data-examples/Examples/1-Access).
