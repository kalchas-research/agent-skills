# Content layer

Use Content when Access is too coarse: typed definitions, response/error objects, async requests, callbacks, closures, caches, or domain-specific services. The common pattern is:

```python
definition = domain.Definition(...)
response = definition.get_data()
df = response.data.df
```

Do not assume every domain supports every execution style. Verify the installed version's Definition class.

Key `lseg-data` 2.0+ behavior across Content definitions:

- HTTP metadata moved from `response` to `response.raw`; `response.data.raw` holds the parsed JSON payload.
- `on_response` was removed from synchronous `get_data()` methods (use `get_data_async` for callbacks).
- `get_data_async()` raises exceptions on server errors.
- `use_field_names_in_headers` was removed; use `header_type` where supported.

## Historical pricing

Namespaces:

- `historical_pricing.events`
- `historical_pricing.summaries`
- enums: `Intervals`, `Adjustments`, `MarketSession`

```python
from lseg.data.content import historical_pricing
from lseg.data.content.historical_pricing import Intervals

events = historical_pricing.events.Definition("LSEG.L").get_data()
daily = historical_pricing.summaries.Definition(
    universe="GBP=",
    interval=Intervals.DAILY,
    count=10,
    fields=["BID", "ASK", "OPEN_PRC", "HIGH_1", "LOW_1"],
).get_data()
```

Parallel async:

```python
responses = await asyncio.gather(
    historical_pricing.events.Definition("VOD.L").get_data_async(
        closure="Vodafone"
    ),
    historical_pricing.summaries.Definition("AAPL.O").get_data_async(
        closure="Apple"
    ),
)
```

`get_data_async` also supports response callbacks in the official examples. Keep closure values request-specific and handle response errors explicitly.

## Pricing

Snapshot:

```python
response = ld.content.pricing.Definition(
    ["EUR=", "GBP=", "JPY=", "CAD="],
    fields=["BID", "ASK"],
).get_data()
```

Stream:

```python
stream = ld.content.pricing.Definition(
    universe=["EUR=", "GBP="],
    fields=["BID", "ASK"],
).get_stream()
stream.on_update(handle_update)
stream.on_complete(handle_complete)
stream.open()
try:
    ...
finally:
    stream.close()
```

Pricing examples also cover stream caches, event callbacks, news streams, streaming chains, and contribution. Contribution is a write operation and requires explicit permission, entitlement, validation, and a confirmed target.

## News

Namespaces: `news.headlines`, `news.story`, `news.top_news` (plus `top_news.hierarchy`), `news.online_reports` (plus `online_reports.hierarchy`), and `news.images`.

```python
from lseg.data.content import news

headlines = news.headlines.Definition("Apple").get_data()
story = news.story.Definition(story_id).get_data()
```

In `lseg-data` 2.1.0+, `Headlines` and `Stories` response classes expose a `metadata` field. Keep headline query, time range, returned story ID, source, and publication time with downstream claims.

## ESG

Namespaces (default ESG endpoint updated from `/v1` to `/v2` in `lseg-data` 2.0):

- `esg.universe`
- `esg.basic_overview`
- `esg.standard_scores`, `esg.full_scores`
- `esg.standard_measures`, `esg.full_measures`
- `lseg.data.content.esg.bulk`

```python
from lseg.data.content import esg

universe = esg.universe.Definition().get_data()
scores = esg.standard_scores.Definition("4295865175").get_data()
```

Bulk ESG uses `bulk.Definition(...).get_db_data()` and depends on the configured bulk database/package. Do not equate unavailable bulk data with a zero score.

## Symbology

```python
from lseg.data.content import symbol_conversion

response = symbol_conversion.Definition("MSFT.O").get_data()
```

Specify requested source and target identifier types when the task requires them. Preserve one-to-many matches; never silently select among listings or share classes.

## Search

```python
from lseg.data.content import search

results = search.Definition("IBM Bonds").get_data()
metadata = search.metadata.Definition(view=search.Views.PEOPLE).get_data()
lookup = search.lookup.Definition(
    view=search.Views.INSTRUMENTS,
    scope="RIC",
    terms="MSFT.O,AAPL.O",
    select="BusinessEntity,DocumentTitle,CUSIP,SEDOL",
).get_data()
```

Use metadata to discover valid searchable/selectable properties for a view rather than guessing them. In `lseg-data` 2.1.0+, `search.Definition` supports the `navigators` property, and Search requests support `archived` to pull news older than 15 months when entitled.

## Fundamental and reference

```python
from lseg.data.content import fundamental_and_reference

response = fundamental_and_reference.Definition(
    ["TRI.N", "IBM.N"],
    ["TR.Revenue", "TR.GrossProfit"],
).get_data()
```

Confirm every `TR.*` field's definition, periodicity, basis, currency, scale, and applicable parameters before comparison.

## Ownership

Coverage:

| Area | Namespaces |
|---|---|
| Consolidated security ownership | `breakdown`, `concentration`, `investors`, `recent_activity`, shareholder reports, top-N concentration |
| Fund ownership | `breakdown`, `concentration`, `holdings`, `investors`, activity and shareholder reports |
| Investor | `ownership.investor.holdings` |
| Insider | shareholder and transaction reports |
| Organization | `ownership.org_info` |

```python
from lseg.data.content import ownership

breakdown = ownership.consolidated.breakdown.Definition(
    "LSEG.L",
    ownership.StatTypes.INVESTOR_TYPE,
).get_data()
holdings = ownership.investor.holdings.Definition("VOD.L").get_data()
```

State report date, ownership basis, investor/fund identifier, and whether values are reported, estimated, or aggregated.

## Estimates

Coverage:

- `estimates.view_summary`: annual, interim, non-periodic measures, recommendations, historical snapshots
- `estimates.view_actuals`: annual and interim
- `estimates.view_summary_kpi`: annual, interim, historical KPI snapshots
- `estimates.view_actuals_kpi`: annual and interim

```python
from lseg.data.content import estimates
from lseg.data.content.estimates import Package

summary = estimates.view_summary.annual.Definition(
    "BNPP.PA",
    Package.BASIC,
).get_data()
actuals = estimates.view_actuals.annual.Definition(
    "BNPP.PA",
    Package.BASIC,
).get_data()
```

Never merge actuals, estimates, consensus, and guidance without retaining their labels, snapshot dates, contributor basis, and fiscal periods.

## IPA financial contracts

Contract namespaces (in `lseg-data` 2.0+, `option` was replaced by `fx_option` and `eti_option`, and IPA constructors require keyword-only arguments):

| Instrument | Namespace |
|---|---|
| Bond | `bond` |
| Cap/floor | `cap_floor` |
| Credit default swap | `cds` |
| ETI option | `eti_option` |
| FX cross | `cross` |
| FX option | `fx_option` |
| Repo | `repo` |
| Swap | `swap` |
| Swaption | `swaption` |
| Term deposit | `term_deposit` |

Simple instrument-code example:

```python
from lseg.data.content.ipa.financial_contracts import bond

response = bond.Definition(instrument_code="US10YT=RR").get_data()
```

Definitions can also take detailed instrument and pricing-parameter objects. Use official enums/constructors and preserve valuation date, market-data date, pricing parameters, instrument tag, fields, and returned errors. Do not perform model arithmetic in place of IPA.

FX-cross examples additionally cover stream caches and events.

## IPA curves and surfaces

| Task | Namespace |
|---|---|
| Forward curves | `ipa.curves.forward_curves` |
| Zero-coupon curves | `ipa.curves.zc_curves` |
| ZC definition discovery | `ipa.curves.zc_curve_definitions` |
| Volatility surfaces | `ipa.surfaces.cap`, `ipa.surfaces.eti`, `ipa.surfaces.fx`, `ipa.surfaces.swaption` |

```python
from lseg.data.content.ipa.curves import zc_curve_definitions

definitions = zc_curve_definitions.Definition(source="Refinitiv").get_data()
```

Discover supported curve definitions before constructing a curve. Preserve valuation date, currency, index, source, interpolation, price side, constituents, and curve tag.

## Custom instruments

Namespace: `lseg.data.content.custom_instruments` (for entitled accounts):

- Management (`custom_instruments.manage`): in v2.0+, `create` was replaced by `create_formula`, `create_basket`, and `create_udc`, alongside `get` and `delete`.
- Retrieval: `custom_instruments.events`, `custom_instruments.summaries`, `custom_instruments.search.Definition` (supports `type` and `limit` in v2.0+), and streaming via `custom_instruments.Definition(...).get_stream()`.

Management calls (`create_*`, `delete`) mutate saved custom instruments; confirm intent and target identifiers before running them.

## Tradefeedr

Namespace: `lseg.data.content.tradefeedr` (added in v2.1.0 for entitled FX algo analytics): `ParentOrderDefinition` and `PreTradeForecastDefinition` (exceptions: `TradefeedrError`, `PreTradeForecastInputSizeMismatch`).

## Execution checklist

1. Open the correct session.
2. Construct the narrowest valid Definition.
3. Prefer one representative request before batching.
4. Inspect `response.data` and response errors, not only `.df`.
5. Verify returned coverage and units.
6. Close streams and session resources.

Source: official [Content notebooks `2.01` through `2.11`](https://github.com/LSEG-API-Samples/Example.DataLibrary.Python/tree/lseg-data-examples/Examples/2-Content).
