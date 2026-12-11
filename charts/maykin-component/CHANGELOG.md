# Changelog

## UNRELEASED

### Added

- Optional Gateway API `HTTPRoute` (`httpRoute.enabled`, default `false`), attached to an existing Gateway through `httpRoute.parentRefs`. Without custom `httpRoute.rules`, all paths are routed to the application Service. The chart does not install the Gateway API CRDs, a Gateway controller or a `Gateway`. See [#451](https://github.com/maykinmedia/charts/issues/451).

### Changed

- Documented `flower.enabled` (still `false` by default) and how to protect Flower with the `FLOWER_BASIC_AUTH` environment variable. See [#521](https://github.com/maykinmedia/charts/issues/521).

## 0.1.0 (2026-11-11)

### Added

- First release of the generic `maykin-component` Helm chart
- `helm-unittest` test suites, run together with `helm lint` in CI
- Tested with [Open VTB](https://github.com/maykinmedia/open-vtb) and [Open Organisatie](https://github.com/maykinmedia/open-organisatie).
