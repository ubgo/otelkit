# Changelog

All notable changes to `ubgo/otelkit` are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/) and the project adheres to
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed
- Require OpenTelemetry Go v1.47.0, the release where the Logs API and SDK became stable: `otel`, `metric`, `trace`, `log`, `sdk`, `sdk/metric`, `sdk/log` and the OTLP/stdout trace and metric exporters at v1.47.0; `otlploghttp`, `otlploggrpc` and `stdoutlog` at v0.23.0; `contrib/otelconf` at v0.27.0. Applies to the core and `contrib/otelkit-grpc`.
- Minimum Go is now 1.26 (required by OpenTelemetry v1.47.0).
- `SetGlobal` registers the logger provider through `otel.SetLoggerProvider`; `go.opentelemetry.io/otel/log/global` is deprecated upstream.

### Fixed
- An application that also uses a library requiring OpenTelemetry v1.47 no longer fails to build through otelkit. Before, otelkit required `sdk/log` v0.20, which does not compile against the stable `log` v1.47 that the other library pulls in, and the application had to add `sdk/log` v1.47 and the matching log exporters to its own `go.mod`. Now `go get github.com/ubgo/otelkit` alone is enough.

### Added
- Core bootstrap: `Init`, `*Telemetry` handle, accessors, `SetGlobal`, ordered
  `Shutdown` (logs → metrics → traces, `errors.Join`), `ForceFlush`, `RunOnSignal`.
- Full `OTEL_*` environment-variable surface with `defaults < file < env` precedence.
- Endpoint/path resolver that owns port (4317/4318) and `/v1/<signal>` construction.
- Resource detectors (process/os/host), `unknown_service:<binary>` fallback,
  `deployment.environment.name`.
- Vendor presets: HyperDX, Grafana Cloud, Honeycomb, Datadog (delta-forced),
  New Relic, Collector, Stdout.
- Loud diagnostics: export-error handler, connectivity probe, opt-in self-test,
  dry-run effective-config print.
- Real no-op on `OTEL_SDK_DISABLED`.
- Declarative-config delegation to `otelconf` via `OTEL_CONFIG_FILE`.
- `contrib/otelkit-grpc`: OTLP/gRPC exporters (keeps `grpc` out of the core).
- 100% line coverage (race) on the core and the gRPC contrib.

### Docs & examples
- Full `docs/` guide set: getting-started, configuration (env-var reference),
  presets (vendor matrix), diagnostics, declarative-config, migration, architecture.
- Runnable `examples/` (01-basic … 08-grpc), each built in CI.
- Architecture Decision Records under `adr/`, copy-paste `snippets/`, and `COVERAGE.md`.
