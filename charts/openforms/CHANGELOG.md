# Changelog

## UNRELEASED

- [`#521`][#521] Flower, the Celery monitoring UI, is now disabled by default (`flower.enabled: false`). Flower can revoke and terminate tasks, and has no authentication unless configured, so running it is now opt-in.

  **Breaking changes**:

  - If you use Flower, set `flower.enabled: true` before upgrading. Otherwise the upgrade removes the Flower Deployment. When you enable Flower, set `settings.flower.basicAuth` (format `user:password`).

[#521]: https://github.com/maykinmedia/charts/issues/521

## 2.0.0 (2026-11-20)

- Bumped the application version to 4.0.7. Please review the upgrade notes of [Open Forms 4.0.0](https://open-forms.readthedocs.io/en/stable/installation/upgrade-400.html) before upgrading.
- The web startup, liveness and readiness probes now use the `/_healthz/`, `/_healthz/livez/` and `/_healthz/readyz/` endpoints instead of `/admin/`. These work with Kubernetes probes since maykin-common 0.20.1, which is used by Open Forms 4.0. Nginx returns 404 for `/_healthz/` so these are not reachable from outside the cluster.
- The default nginx image repository changed from `nginxinc/nginx-unprivileged` to `nginx/nginx-unprivileged` (`nginx.image.repository`). The new repository contains a security fix in the Brotli library.

  **Breaking changes**:

  - This chart version requires Open Forms 4.0 or newer, because the `/_healthz/` probes don't work with Open Forms 3.5.
  - The lowest nginx version that works with this chart is `1.31.9-alpine`. If your `nginx.image.tag` points to an older version, set it to `1.31.9-alpine` or newer before upgrading.

## 1.14.0 (2026-11-18)

- Bumped the application version to 3.5.15. Please review the upgrade notes of [Open Forms 3.4.0](https://open-forms.readthedocs.io/en/stable/installation/upgrade-340.html) and [Open Forms 3.5.0](https://open-forms.readthedocs.io/en/stable/installation/upgrade-350.html) before upgrading.
- Updated the container health checks to use the new health checks of Open Forms 3.5.0 (using maykin-common). See the "Probes" section of the README for details.

  - Web: the startup, liveness and readiness probes still use the `/admin/` endpoint. The `/_healthz/` endpoints of Open Forms 3.5 don't work with Kubernetes probes (fixed in maykin-common 0.20.1, which Open Forms 3.5 doesn't use yet). Nginx returns 404 for `/_healthz/` so these are not reachable from outside the cluster.
  - Worker: added a startup probe ('worker.startupProbe') based on the readiness file. The liveness probe now uses 'maykin-common worker-health-check'. Both are enabled by default.
  - Beat: added startup and liveness probes using 'maykin-common beat-health-check'. These are disabled by default and can be enabled with 'beat.probesEnabled: true'.
  - Flower: the liveness and readiness probes now use 'maykin-common health-check' against Flower's `/healthcheck` endpoint (prefixed with `settings.flower.urlPrefix` if set) instead of a TCP check. This endpoint doesn't require authentication, so the probes also work when `FLOWER_BASIC_AUTH` is set.

  **Breaking changes**:

  - The `worker.livenessProbe.exec` value has been removed, the command is now defined in the chart.
  - The `worker.maxWorkerLivenessDelta` value and the `MAX_WORKER_LIVENESS_DELTA` environment variable have been removed, they are no longer used by Open Forms.

## 1.13.1 (2026-11-04)

- Upgrade `redis` to 8.10

## 1.13.0 (2026-08-24)

- Add Helm hooks to ensure the `job-config` runs at the correct stage of the release lifecycle.

## 1.12.0 (2026-02-09)

- Remove the config map with the clean-logs script. Since version `2.7.0` of the Open Forms app, it is not needed to prune the emails, while from `3.3.0`, Open Forms uses version `5.0.0` of `django-timeline-logger`, which includes a management command to prune the logs. The cronjob now uses this command instead of the script.

  **Note**: the command in `django-timeline-logger` deletes the requested logs in one go, so if there are too many logs to delete, the job might be OOM killed.


## 1.11.6 (2025-12-11)

- Upgraded open-forms app version from 3.3.0 to 3.3.9 (which includes a patch for CVE-2025-64515)

## 1.11.5 (2025-11-12)

- Fix missing bracket in nginx configuration
- Removed `application/javascript js;` from the extra types, as this is already defined in the `/etc/nginx/mime.types`. No more warnings are now present in the Nginx logs of the container on startup.

## 1.11.3 (2025-11-11)

- Add allowed MIME-type for Javascript in static file serving

## 1.11.2 (2025-10-30)
- Improve static file serving version check in `_helpers.tpl`:
  - Extract and compare semantic version from image tags (e.g. `all-extensions-3.3.1`)

## 1.11.1 (2025-10-29)
- Added Content Security Policy (CSP) configuration options:
  - `settings.csp.reportOnly`: Enable CSP report-only mode (default: false)
  - `settings.csp.log`: Log violation reports to stdout/files/Sentry (default: true)
  - `settings.csp.reportPercentage`: Percentage of violations to report, 0.0-1.0 (default: 1.0)
- Add `settings.sessionCookieDomain` to configure the Django `SESSION_COOKIE_DOMAIN` setting (default: empty, not set)

## 1.11.0 (2025-10-21)
- [#267] Add nginx static file serving support
  - Added `nginx.staticFileServing.enabled` (default: true) to enable/disable static file serving directly from nginx 
  - Hard coded mount path /srv/static/ as a place for the static files
  - Includes automatic version checking to ensure static file serving only works with compatible OpenForms versions (>= 3.3.0)

## 1.10.2 (2025-09-14)
- Fixed Flower deployment to use the `flower.extraVolumes` instead of `extraVolumes` and `flower.extraVolumeMounts` instead of `extraVolumeMounts`.

## 1.10.1 (2025-09-13)
- [#300] Add startup probe to improve deployment reliability
  - Add startup probe with 5+ minute timeout for application initialization
  - Configuration: 15s initial delay + 30 failures × 10s period = 5 minutes 15 seconds total
  - Prevents premature pod restarts during complex startup scenarios (database migrations, static file collection)

## 1.10.0 (2025-10-03)

- Added environment variables to manage Open Telemetry configuration.
- Updated the example yaml for automatic configuration.

**Upgrade notes**

⚠️ When upgrading to Open Forms 3.3, a number of manual actions are required. See the [changelog](https://open-forms.readthedocs.io/en/3.3.0/changelog.html) for more details.

In addition, the data in the `configuration.data` value regarding the OIDC configuration (`oidc_db_config_admin_auth`) should be updated to the new format.
Look at the example in the `values.yaml` file to see the new format.

## 1.9.0 (2025-08-20)
##### Upgraded 
- Redis Bitnami Helm subchart to version `22.0.1`
- Common Bitnami Helm subchart to version `2.31.4`
##### Changed
- Redis: Migrated from Bitnami to official Redis container image (`8.0`, pinned) 

## 1.8.10 (2025-08-06)

- Enhanced `extraVolumes` and `extraVolumeMounts` for Flower container configuration. Previously applied to all containers, now supports targeting Flower container. Allows more granular control over volume mounting.
- Warning: This change affects deployments that previously relied on extraVolumes and extraVolumeMounts being applied globally across all containers. extraVolumes and extraVolumeMounts now exclusively target the Flower container. Action: Move configurations to the appropriate container-specific sections.

## 1.8.9 (2025-07-29)

- Adding extra env variable `crossOriginOpenerPolicy` to control browser cross-origin window handling; recommended: "unsafe-none" for development, "same-origin" for production; includes validation to ensure only valid values are used

## 1.8.8 (2025-07-24)

- Fixed worker deployment which was using the wrong value to determine if autoscaling is enabled (autoscaling.enabled instead of worker.autoscaling.enabled).

## 1.8.7 (2025-07-18)

- Removing initContainer used in the past for the serup configuration. [ It is no longer supported, and unnecessary ]

## 1.8.6 (2025-07-03)

- Adding extra env variable `EMAIL_TIMEOUT` defined with `settings.email.timeout:`

## 1.8.5 (2025-06-11)

- Add extra volumes and volumemounts for nginx so it can be deployed with readOnlyRootFilesystem: true

## 1.8.4 (2025-04-25)
- [#193] Fix missing dependency on bitnami common

## 1.8.3 (2025-04-08)

- Adding TLS secret to the helm template files. To be used with plain text certificates and when private web certificate is required as opposed to let's encrypt one for example.

## 1.8.2 (2025-03-28)

- Fixed a typo related to configuration-data.yaml file. The double entry for `metadata:` is now removed.

## 1.8.1 (2025-03-12)

- [#197] Increase default `replicaCount` for the web app. Increase the (commented out) resources requests values for the web app, the worker and celery beat. Increase the default the resources requests values for redis.

## 1.8.0 (2025-01-29)

Stable release with support of [django-setup-configuration](https://github.com/maykinmedia/django-setup-configuration). 

- Fixed the configuration-secrets.yaml template to render only if no existing secret is present in the cluster (needed for example if using sealed secrets).

## 1.8.0-beta.0 (2025-01-10)

- [#148] Replace the worker liveness probe with the `celery inspect active` command. This should detect when a worker is down and should not interrupt long running tasks.
- [#119] Update the syntax of the worker liveness probe. The worker probes now can be enabled/disabled with:

```yaml
worker:
  livenessProbe:
    enabled: true # true | false
```
