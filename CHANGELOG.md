# Changelog

All notable changes to `BabelQueue.MassTransit` are documented here. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). The envelope wire
format is versioned separately by `meta.schema_version` (currently **1**).

## [Unreleased]

## [1.1.2] - 2026-12-29

Metadata only: no source, behaviour, dependency or wire change (`schema_version` stays 1).

### Changed

- Package description and tags, and the README opening, now use the canonical BabelQueue definition.
- Vendored conformance suite updated to v1.13.0 (tests only; no source or wire change, `schema_version` stays 1). CI pins `BQ_CONFORMANCE_VERSION` to 1.13.0; the `fetch.sh` sha256 (`BQ_FETCH_SH_SHA256`) is unchanged, the 1.13.0 script is byte-identical.
- CI pins the `fetch.sh` it downloads by sha256 (`BQ_FETCH_SH_SHA256`) before running it.

## [1.1.1] - 2026-10-10

### Changed
- **Cross-SDK conformance (GR-5).** The canonical `conformance/` suite (v1.0.0) is vendored under
  `tests/BabelQueue.MassTransit.Tests/conformance` and `BabelQueueConformanceTests` drives the
  manifest's `cases`, `roundtrip`, `data_shape` and `forbidden_keys` sections through
  `BabelEnvelopeJsonConverter` (deserialize accept/reject, serialize == `EnvelopeCodec.Encode`,
  deserialize -> serialize unknown-key preservation). CI gains a `conformance` drift-guard job and `ci-green` now requires it.
  Test-only; no change to the public API or the wire envelope.

### Fixed
- **Dependency floor:** `BabelQueue.Core` raised to **1.8.0** (was 1.4.0, the header-carrier seam version). 1.8.0 preserves
  unknown top-level and `meta` envelope keys on re-emit (forward compatibility, GR-5); with 1.4.0 the converter dropped them.

## [1.1.0] - 2026-06-21

### Added
- **OTel `traceparent` propagation (ADR-0028).** `BabelQueuePublisher.PublishWithHeadersAsync(urn,
  data, headers, queue, traceId)` writes an out-of-band header carrier (e.g. a W3C `traceparent`
  from `Telemetry.PublishAsync(…, headers, …)`) onto `SendContext.Headers` — MassTransit's native
  per-message metadata channel — **beside** the canonical envelope (GR-1), never inside it. The
  consume side reads them back from `ConsumeContext.Headers` via
  `MassTransitHeaders.Extract(ctx.Headers)` → `Dictionary<string,string>` to hand to
  `Telemetry.Wrap(handler, headers)`, so a consumer span becomes a true child of the producer span;
  with no `traceparent` it falls back to the v0.1 `trace_id` mapping (no regression). A header-less
  send is identical to before.

## [1.0.0] - 2026-06-07

**1.0.0 — the public API is now SemVer-stable**: breaking changes require a MAJOR,
following the deprecation policy. The wire envelope is unchanged
(`schema_version: 1`). Full reference at [babelqueue.com](https://babelqueue.com).

### Changed
- Require `BabelQueue.Core 1.0.0`.

### Internal
- CI enforces **Roslyn analyzers** (`AnalysisLevel=latest-recommended`, warnings as
  errors) and a **coverlet line-coverage gate** (`/p:Threshold=90`). Added DI /
  config tests (incl. an in-memory-bus `UseBabelQueueEnvelopes` test) — line
  coverage is 100%.

## [0.1.0] - 2026-06-06

### Added
- `BabelEnvelopeJsonConverter` — a `System.Text.Json` converter that encodes/decodes
  the canonical BabelQueue envelope via the core `EnvelopeCodec`, byte-for-byte. Used
  by MassTransit's raw JSON serializer (or any STJ usage).
- `UseBabelQueueEnvelopes()` — bus configuration that registers the converter and
  switches MassTransit to raw JSON, so the wire body is the canonical envelope.
- `AddBabelQueueEnvelopes(JsonSerializerOptions)` — add the converter to any options.
- `BabelQueuePublisher` — ergonomic producer over `ISendEndpointProvider`
  (`PublishAsync(urn, data, queue)`); `AddBabelQueuePublisher()` DI helper.

### Notes
- Pre-1.0: the public API may change before the `1.0.0` tag.
- Built on `BabelQueue.Core`; targets .NET 8 and MassTransit 8+.

[Unreleased]: https://github.com/BabelQueue/babelqueue-dotnet-masstransit/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/BabelQueue/babelqueue-dotnet-masstransit/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/BabelQueue/babelqueue-dotnet-masstransit/releases/tag/v0.1.0
