# Changelog


## UNRELEASED

- Documented `flower.enabled` (still `false` by default) and how to protect Flower with `settings.flower.basicAuth`. See [#521](https://github.com/maykinmedia/charts/issues/521).

## 2.2.0 (2026-11-04)

- Bumped the application version to 1.17.0
- Added container health checks using `maykin-common`, including liveness and readiness probes to monitor application health and ensure that unhealthy containers are detected and restarted when necessary.
- Upgrade `redis` to 8.10

## 2.1.0 (2026-08-21)

- Bumped the application version to 1.16.2
- Exposed `enableServiceLinks` for the deployment of the pod that runs the uWSGI server. Default value is `false`.
  This fixes the automatic override of `OPENNOTIFICATIES_PORT`, which overrides `uwsgi_port`, which caused the problem with the health checks.
- Add Helm hooks to ensure the `job-config` runs at the correct stage of the release lifecycle.
- Add application settings for outgoing request logging configuration

  - `LOG_REQUESTS`
  - `LOG_OUTGOING_REQUESTS_DB_SAVE`
  - `LOG_OUTGOING_REQUESTS_DB_SAVE_BODY`
  - `LOG_OUTGOING_REQUESTS_RESET_DB_SAVE_AFTER`
  - `LOG_OUTGOING_REQUESTS_MAX_AGE`

## 2.0.0 (2026-06-19)

**Warning**

⚠️ This release contains breaking changes.

- Upgraded Open Notificaties to **1.16.0**.
- Removed `RabbitMQ` support from the Helm chart, including all RabbitMQ-related configuration values.
- Updated the default Celery configuration to use Redis for both `CELERY_BROKER_URL` and `CELERY_RESULT_BACKEND`.

**Changes**

- Added new settings for notifications:

  - `NOTIFICATION_LIMIT` 
  - `NOTIFICATION_SEC_INTERVAL`

- Increased the default `CELERY_WORKER_CONCURRENCY` from **4** to **100** to align with Open Notificaties 1.16.0 (the concurrency mode for the worker changed from processes to threads, reducing the memory footprint and making it cheaper to increase concurrency)
- Enabled support for the periodic notification processing task through Celery Beat.

## 1.13.1 (2026-02-09)

- Updated the Readme.

## 1.13.0 (2025-12-31)

**Warning**

⚠️ This release contains breaking changes.

The library `mozilla-django-oidc-db` has been bumped to `1.1.0`, which introduces a new data format. 

The new configuration must be used, as it splits the previous solo model configuration into OIDCProvider and OIDCClient configurations, making it easier to re-use identity provider settings across multiple client IDs.

Refer to the example in the values file or consult the openzaak configuration documentation. 

**Changes**

- Added support for the enivornment variables needed to configure Open Telemetry.
- [#188] Deleted possibility of running the automatic configuration with an init container, since this was broken and not usable.
- Updated the example in the values.yaml file to reflect the expected new OIDC config.

## 1.12.0 (2025-10-28)

**Warning**

⚠️ This release contains breaking changes.

The application version was updated to `1.13.0`. This version of the application uses version `0.9.0` of the `django-setup-configuration` library.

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
- Updated application to version 1.13.0.
- Updated job-config to no longer perform the `envsubst` command.
- Updated the yaml configuration example to reflect the use of environment variables.
- Add TIME_LEEWAY environment variable for JWT validation time tolerance (replaces deprecated JWT_LEEWAY) (default: nil)

## 1.11.1 (2025-09-09)

- [#283] Add RabbitMQ consumer timeout configuration to prevent errors with long-running tasks
- Set consumer_timeout to 24 hours (86400000ms) to handle Open Notificaties tasks scheduled more than 30 minutes in the future


## 1.11.0 (2025-08-26)
##### Upgraded
- RabbitMQ Bitnami Helm subchart: Upgraded from version `11.7.1` to `16.0.12`
  * RabbitMQ Application: Upgraded from version `3.11.8` to `4.1.3`
- Added "dummy" value for rabbitmq.auth.password: To prevent upgrade errors. ( NOTE: If you remove existingPasswordSecret configuration and want to use direct passwords change the password from "dummy" to your actual RabbitMQ password. )
##### Changed
- RabbitMQ Container Image: Pinned to `4.1.3-debian-12-r0` (previously default image `3.11.8-debian-11-r0`)
- RabbitMQ: (Temporary) migrated from the bitnami to the bitnamilegacy container image repository

## 1.10.0 (2025-08-24)
##### Upgraded
- Redis Bitnami Helm subchart to version `22.0.1`
- Common Bitnami Helm subchart to version `2.31.4`
##### Changed
- Redis: Migrated from Bitnami to official Redis container image (`8.0`, pinned)

## 1.9.5 (2025-08-14)

- Add configurable log level via LOG_LEVEL environment variable (default: INFO)

## 1.9.4 (2025-07-24)

- Fixed worker deployment which was using the wrong value to determine if autoscaling is enabled (autoscaling.enabled instead of worker.autoscaling.enabled).

## 1.9.3 (2025-07-18)

- Added default values for the 8 `DB_POOL` env variables

## 1.9.2 (2025-07-10)

- Added the env variable `SITE_DOMAIN`, which should contain the primary domain where the application is hosted.
- Added 8 env variables (`db_pool_min_size`, `db_pool_max_size`, `db_pool_timeout`, `db_pool_max_waiting`, `db_pool_max_lifetime`, `db_pool_max_idle`, `db_pool_reconnect_timeout`, `db_pool_num_workers`) for DB POOL related to postgres performance. In addition `db_conn_max_age` variable created. ( To be used from version 2.11.0 )

## 1.9.1 (2025-07-02)

- Fixed env variable name `PUBLISH_BROKER_URL` in secrets.yaml

## 1.9.0 (2025-05-08)

- [open-zaak/open-notificaties#240] Expose `result_expires` Celery setting via envvar

## 1.8.4 (2025-05-14)

- Fixed missing environment variable `NOTIFICATION_REQUESTS_TIMEOUT`.

## 1.8.3 (2025-04-25)
- [#193] Fix missing dependency on bitnami common

## 1.8.2 (2025-03-28)

- Fixed a typo related to configuration-data.yaml file. The double entry for `metadata:` is now removed.

## 1.8.1 (2025-03-12)

- [#197] Increase default `replicaCount` for the web app. Increase the (commented out) resources requests values for the web app, the worker and celery beat. Increase the default the resources requests values for redis and rabbitmq.

## 1.8.0 (2025-02-05)

Stable release with support of [django-setup-configuration](https://github.com/maykinmedia/django-setup-configuration). 

- Fixed the configuration-secrets.yaml template to render only if no existing secret is present in the cluster (needed for example if using sealed secrets).
- Added the possibility to add/use a secret with a custom name for the django-setup-configuration job.
- Removed these env vars from the secret, as they are no longer used: `NOTIF_OPENZAAK_SECRET`, `OPENZAAK_NOTIF_SECRET` as these settings are now managed with django-setup-configuration.
- Removed these env vars from the config map, as they are no longer used: `DEMO_CONFIG_ENABLE`, `SITES_CONFIG_ENABLE`, `OPENNOTIFICATIES_DOMAIN`, `OPENNOTIFICATIES_ORGANIZATION`, `AUTHORIZATION_CONFIG_ENABLE`, `AUTORISATIES_API_ROOT`, `NOTIF_OPENZAAK_CLIENT_ID`, `OPENZAAK_NOTIF_CONFIG_ENABLE`, `OPENZAAK_NOTIF_CLIENT_ID` as these settings are now managed with django-setup-configuration.

## 1.8.0-beta.1 (2025-01-23)

- [#170] Add autoscaling behavior for ON

## 1.8.0-beta.0 (2025-01-22)

- [#169] Add pdb for worker

## 1.7.0-beta.0 (2025-01-10)

- [#148] Replace the worker liveness probe with the `celery inspect active` command. This should detect when a worker is down and should not interrupt long running tasks.
- [#119] Update the syntax of the worker liveness probe. The worker probes now can be enabled/disabled with:

```yaml
worker:
  livenessProbe:
    enabled: true # true | false
```
