
# Changelog

## UNRELEASED

- [`#521`][#521] Flower, the Celery monitoring UI, is now disabled by default (`flower.enabled: false`). Flower can revoke and terminate tasks, and has no authentication unless configured, so running it is now opt-in.
- Added `settings.flower.basicAuth` (format `user:password`) to protect Flower with basic authentication. It is stored in the chart's Secret as `FLOWER_BASIC_AUTH`.

  **Breaking changes**:

  - If you use Flower, set `flower.enabled: true` before upgrading. Otherwise the upgrade removes the Flower Deployment. When you enable Flower, set `settings.flower.basicAuth` (format `user:password`).

[#521]: https://github.com/maykinmedia/charts/issues/521

## 0.5.2 (2026-11-04)

- Upgrade `redis` to 8.10

## 0.5.1 (2026-09-25)

- Corrected image repository from openproduct to open-product

## 0.5.0 (2026-09-02)
- Bumped the application version to 1.9.0
- Exposed `enableServiceLinks` for the deployment of the pod that runs the uWSGI server. Default value is `false`. 
  This fixes the automatic override of `OPENPRODUCT_PORT`, which overrides `uwsgi_port`, which caused the problem with the health checks.
- Added the `JSONSCHEMA_USE_FORMAT_CHECKER` setting to control JSON Schema format validation. The default value is `true`.
- Added Helm hooks to ensure the `job-config` runs at the correct stage of the release lifecycle.
- Added envvars for failed notification rescheduling

  - `LOG_NOTIFICATIONS_IN_DB` 
  - `NOTIFICATION_NUMBER_OF_DAYS_RETAINED` 

- Fix application settings for outgoing request logging configuration

  - `LOG_LEVEL`
  - `LOG_REQUESTS`
  - `LOG_OUTGOING_REQUESTS_DB_SAVE`
  - `LOG_OUTGOING_REQUESTS_DB_SAVE_BODY`
  - `LOG_OUTGOING_REQUESTS_RESET_DB_SAVE_AFTER`
  - `LOG_OUTGOING_REQUESTS_MAX_AGE`

## 0.4.1 (2026-04-29)
- Bumped application version from 1.7.0 to 1.7.1

## 0.4.0 (2026-04-28)
- Bumped application version from 1.6.0 to 1.7.0
- Added missing config variables RUN_SETUP_CONFIG & LOAD_UPL

## 0.3.1 (2026-04-21)

- Update the Readme.

## 0.3.0 (2026-01-19)
- Bumped application version from 1.0.0 to 1.6.0
- Added support for the environment variables needed to configure Open Telemetry.
- Added siteDomain value
- Added missing config for OPENPRODUCT_SUPERUSER_* fields

## 0.2.1 (2025-09-11)
- [#290] Fix mising env variable dbPool.enable (default: false)
- Change db pool variable names to camel case
- **Warning**
⚠️ This release contains breaking changes.
    - Rename database pool variables from snake_case to camelCase
    - Old: `db_pool.*` → New: `dbPool.*`
    - **Migration required**: Update values.yaml with new variable names

    - **Upgrade procedure**:

In the `values.yaml` value, any variable using `db_pool` should be `dbPool`, for example:

```yaml
    db_pool:
      enabled: false
      db_pool_min_size: 4 
      db_pool_max_size: 4
```

should be changed to:

```yaml
    dbPool:
      enabled: false
      dbPoolMinSize: 4
      dbPoolMaxSize: 4
```

## 0.2.0 (2025-08-24)
##### Upgraded 
- Redis Bitnami Helm subchart to version `22.0.1`
- Common Bitnami Helm subchart to version `2.31.4`
##### Changed
- Redis: Migrated from Bitnami to official Redis container image (`8.0`, pinned)

## 0.1.1 (2025-07-23)

- Added 8 env variables (`db_pool_min_size`, `db_pool_max_size`, `db_pool_timeout`, `db_pool_max_waiting`, `db_pool_max_lifetime`, `db_pool_max_idle`, `db_pool_reconnect_timeout`, `db_pool_num_workers`) for DB POOL related to postgres performance. In addition `db_conn_max_age` variable created.

## 0.1.0 (2025-04-21)

- Initial create Openproduct helm chart
