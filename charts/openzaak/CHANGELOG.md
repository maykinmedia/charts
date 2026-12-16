# Changelog

## UNRELEASED

- [`#521`][#521] Flower, the Celery monitoring UI, is now disabled by default (`flower.enabled: false`). Flower can revoke and terminate tasks, and has no authentication unless configured, so running it is now opt-in.

  **Breaking changes**:

  - If you use Flower, set `flower.enabled: true` before upgrading. Otherwise the upgrade removes the Flower Deployment. When you enable Flower, set `settings.flower.basicAuth` (format `user:password`).

[#521]: https://github.com/maykinmedia/charts/issues/521

## 1.16.1 (2026-12-10)

- Bumped the application version to 1.31.2
- Upgrade `redis` to 8.10
- The nginx image moved from `nginxinc/nginx-unprivileged` to `nginx/nginx-unprivileged`
  **Upgrade note**: if you pin `nginx.image.tag` to a tag that doesn't exist in `nginx/nginx-unprivileged`, pick a newer tag or keep the old repository with `nginx.image.repository: nginxinc/nginx-unprivileged`.

## 1.16.0 (2026-10-29)

- Bumped the application version to 1.31.1
- Expose the Deployment update strategy per component: `strategy` (web), `worker.strategy`, `nginx.strategy`, `flower.strategy` and `beat.strategy`, rendered as-is as `.spec.strategy` when set. Empty (the default) keeps the Kubernetes default, so existing releases render unchanged.
  Typical uses: `{type: RollingUpdate, rollingUpdate: {maxSurge: 0, maxUnavailable: 1}}` on the worker, so a rollout no longer briefly runs an extra worker pod (which counts against a namespace ResourceQuota), and `{type: Recreate}` on beat, so two schedulers never overlap.
- Add `beat.enabled` (default `true`), like `flower.enabled`: `false` skips the Celery beat Deployment, where `replicaCount: 0` still rendered an empty one.

## 1.15.0 (2026-08-21)

- Bumped the application version to 1.30.0.
- Added container health checks using `maykin-common`, including liveness and readiness probes to monitor application health and ensure that unhealthy containers are detected and restarted when necessary.
- Add Helm hooks to ensure the `job-config` runs at the correct stage of the release lifecycle.
- Add application settings for outgoing request logging configuration

  - `LOG_LEVEL`
  - `LOG_REQUESTS`
  - `LOG_OUTGOING_REQUESTS_DB_SAVE`
  - `LOG_OUTGOING_REQUESTS_DB_SAVE_BODY`
  - `LOG_OUTGOING_REQUESTS_RESET_DB_SAVE_AFTER`
  - `LOG_OUTGOING_REQUESTS_MAX_AGE`

## 1.14.2 (2026-07-07)

- Bumped the application version to 1.28.3.
- Exposed enableServiceLinks for the deployment of the pod that runs the uWSGI server. Default value is `false`.
  This fixes the automatic override of `OPENZAAK_PORT`, which overrides `uwsgi_port`, which caused the problem with the health checks.

## 1.14.1 (2026-05-07)

- Bumped the application version to 1.28.1.

## 1.14.0 (2026-02-13)

- Bumped the application version to 1.27.0.
- Added support for the environment variables to configure Azure Blob Storage and S3 storage for the Documenten API.
- Added support for the environment variables `ENABLE_CLOUD_EVENTS` and `NOTIFICATIONS_SOURCE` to configure cloud events.
- Removed leftover variables `NOTIF_OPENZAAK_SECRET` and `OPENZAAK_NOTIF_SECRET` which were no longer used in Open Zaak.

## 1.13.1 (2026-02-06)

- Updated the Readme.


## 1.13.0 (2025-12-19)

**Warning**

⚠️ This release contains breaking changes.

With the upgrade from openzaak 1.25.0 to 1.26.0 is mozilla-django-oidc-db bumped to 1.1.0. This requires a new data format.

The new configuration must be used, as it splits the previous solo model configuration into OIDCProvider and OIDCClient configurations, making it easier to re-use identity provider settings across multiple client IDs.

Refer to the example in the values file or consult the openzaak configuration documentation.

**Changes**
- update openzaak container version to 1.26.0
- update examples in values.yaml to reflect the expected new OIDC config
- Include new values for openTelemetrySDK support. Check openzaak documentation for more info.

---


## 1.12.0 (2025-10-28)

**Warning**

⚠️ This release contains breaking changes.

The application version was updated to `1.25.0`. This version of the application uses version `0.9.0` of the `django-setup-configuration` library.

This version of `django-setup-configuration` removes the need to use `envsubst` to inject secrets into the yaml file used to
configure the application. It supports extracting secrets directly from environment variables.

---

**Upgrade procedure**

In the `configuration.data` value, any value using the `envsubst` syntax `${...}`, for example:

```yaml
oidc_rp_client_secret: ${keycloak_client_secret}
```
should be changed to:
```yaml
oidc_rp_client_secret:
  value_from:
    env: KEYCLOAK_CLIENT_SECRET
```
Note: It is still possible to specify values directly.
**Changes**
- Updated application to version 1.25.0.
- Updated job-config to no longer perform the `envsubst` command.
- Updated the yaml configuration example to reflect the use of environment variables.

## 1.11.2 (2025-10-28)
- Removed initContainer as an option for running the setup configuration

## 1.11.1 (2025-10-28)
- Add startup probe to improve deployment reliability
  - Add startup probe with 5+ minute timeout for application initialization
  - Configuration: 15s initial delay + 30 failures × 10s period = 5 minutes 15 seconds total
  - Prevents premature pod restarts during complex startup scenarios (database migrations, static file collection)
- Updated health check probes to use `/admin/` endpoint instead of `/` for better application readiness detection

## 1.11.0 (2025-08-08)

- [open-zaak/open-zaak#2132] Expose `result_expires` Celery setting via environment variable `CELERY_RESULT_EXPIRES`.
- Add TIME_LEEWAY environment variable for JWT validation time tolerance (replaces deprecated JWT_LEEWAY) (default: nil)
- Add DB_DISABLE_SERVER_SIDE_CURSORS environment variable to prevent cursor-related errors (default: false)
- Add 8 environment variables (`DB_POOL_MIN_SIZE`, `DB_POOL_MAX_SIZE`, `DB_POOL_TIMEOUT`, `DB_POOL_MAX_WAITING`, `DB_POOL_MAX_LIFETIME`, `DB_POOL_MAX_IDLE`, `DB_POOL_RECONNECT_TIMEOUT`, `DB_POOL_NUM_WORKERS`) for database connection pooling settings.
- Added `DB_CONN_MAX_AGE` environment variable.

## 1.10.1 (2025-08-28)
- **Nginx** configmap extra variables added. A general configuration `config.clientMaxBodySize` (defaults to 4G)
- Hard coded nginx config values were made to be variables: `proxyConnectTimeoutSeconds` and `proxyReadTimeoutSeconds` (both default to 300 sec).
- Removing individual endpoints for nginx config locations, namely `/documenten/api/v1/enkelvoudiginformatieobjecten` and `/documenten/api/v1/bestandsdelen`.

## 1.10.0 (2025-08-23)
##### Upgraded
- Redis Bitnami Helm subchart to version `22.0.1`
- Common Bitnami Helm subchart to version `2.31.4`
##### Changed
- Redis: Migrated from Bitnami to official Redis container image (`8.0`) [pinned]

## 1.9.0 (2025-07-09)

- Upgrade the chart version with respect to Openzaak version 1.21.2

## 1.8.4 (2025-07-09)

- Adding extra env variable `zaakIdentificatieGenerator` with 2 possible values: *use-start-datum-year*, *use-creation-year*
- Adding env variable `siteDomain` defines primary domain of Openzaak

## 1.8.3 (2025-06-11)

- Add extra volumes and volumemounts for nginx so it can be deployed with readOnlyRootFilesystem: true

## 1.8.2 (2025-04-25)
- [#193] Fix missing dependency on bitnami common

## 1.8.1 (2025-03-12)

- [#197] Increase default `replicaCount` for the worker and the web app. Increase the (commented out) resources requests values for the web app, the worker, nginx and celery beat. Increase the default the resources requests values for redis.

## 1.8.0 (2025-02-17)

Stable release with support of [django-setup-configuration](https://github.com/maykinmedia/django-setup-configuration).

- Fixed the configuration-secrets.yaml template to render only if no existing secret is present in the cluster (needed for example if using sealed secrets).
- Removed support for the following environment variables: `SITES_CONFIG_ENABLE`, `OPENZAAK_DOMAIN`, `OPENZAAK_ORGANIZATION`, `NOTIF_OPENZAAK_CONFIG_ENABLE`, `NOTIF_OPENZAAK_CLIENT_ID`, `OPENZAAK_NOTIF_CONFIG_ENABLE`, `NOTIF_API_ROOT`, `OPENZAAK_NOTIF_CLIENT_ID`, `OPENZAAK_SELECTIELIJST_CONFIG_ENAB`, `SELECTIELIJST_API_ROOT`, `SELECTIELIJST_API_OAS`, `SELECTIELIJST_ALLOWED_YEARS`, `SELECTIELIJST_DEFAULT_YEAR`. The settings that used to be configured with these variables can now be configured via django setup configuration.
- Removed variable `DEMO_CONFIG_ENABLE` because it is not supported by the application.

## 1.8.0-beta.0 (2025-01-28)

- [#172] Add Horizontal Pod Autoscaler for nginx. Fix the deployment to look for the `.Values.worker.autoscaling.enabled` value instead of the `.Values.autoscaling.enabled` when setting the replicas of the worker.


## 1.7.0-beta.0 (2025-01-10)

- [#148] Replace the worker liveness probe with the `celery inspect active` command. This should detect when a worker is down and should not interrupt long running tasks.
- [#119] Update the syntax of the worker liveness probe. The worker probes now can be enabled/disabled with:

```yaml
worker:
  livenessProbe:
    enabled: true # true | false
```
