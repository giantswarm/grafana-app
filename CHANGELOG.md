# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add `grafanaMcp.enabled` to run grafana-mcp, a second Grafana instance for mcp-observability-platform that shares the main Grafana's database.
- Fail the install when `grafanaMcp.image` differs from `grafana.image`.
- Fail the install when `grafanaMcp.grafana.ini.database.type` is empty or `sqlite3`.
- Admit only the MCP server, the image renderer and the metrics scrapers to grafana-mcp, turned off with `grafanaMcp.ciliumNetworkPolicy.enabled: false`.
- Let grafana-mcp render images with the main Grafana's image renderer.
- Sign in each mcp-observability-platform caller to grafana-mcp with their Dex token.
- Fail the install when `grafanaMcp.grafana.ini.auth.jwt.expect_claims` misses the Dex issuer (`iss`) or the audience (`aud`).
- Grant grafana-mcp org roles only for groups of the Dex connector that the org mapping names, for example `giantswarm-github:admins`.

### Fixed

- Show the Giant Swarm logo in Grafana 13.3.

## [2.45.0] - 2026-12-07

### Added

- Add `postgresqlCluster.crossplane.azure.subnetId` to create the Azure storage private endpoint in a custom subnet.

## [2.44.0] - 2026-11-24

### Added

- PostgreSQL backups to S3 can take their keys from an existing Secret, `postgresqlCluster.objectStorage.s3.existingSecret`.
- PostgreSQL backups to S3 can trust a private CA, `postgresqlCluster.objectStorage.s3.endpointCA`.
- PostgreSQL backups to S3 can use server-side encryption, `postgresqlCluster.backup.encryption`.
- On the Standalone Observability Platform, PostgreSQL backups fall back to the platform's `global.objectStorage`: its S3 endpoint, region, bucket and credentials Secret.

## [2.43.0] - 2026-11-17

### Added

- `branding.enabled` value to disable the Giant Swarm branding ConfigMap.
- `postgresqlCluster.podMonitor.enabled` value to install the PostgreSQL cluster without the Prometheus Operator CRDs.

### Changed

- Derive the `app.kubernetes.io/instance` label from the Helm release name.

## [2.42.0] - 2026-10-26

### Changed

- Upgrade grafana chart: 13.5.1 => 14.1.0
- Set sidecar `sizeLimit` defaults to `""` to match the upstream values schema.
- Fix `appVersion`: 13.2.0 => 13.2.4

## [2.41.0] - 2026-09-30

### Added

- Added the Grafana image renderer configuration, disabled by default.
- Added a CiliumNetworkPolicy for the image renderer.
- Documented image rendering in the chart README.

### Changed

- Updated `values.schema.json` for the `imageRenderer` values.
- Upgrade grafana chart: 12.11.2 => 13.2.7
- Upgrade postgresql-cnpg: 18.4 => 18.6

### Fixed

- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.
- Trim trailing `.` from the `helm.sh/chart` label, to fix build.

## [2.40.0] - 2026-08-24

### Added

- Brand Grafana with the Giant Swarm logo mark and favicon, by mounting the assets in
  `helm/grafana/branding` over the ones the Grafana image ships. Set
  `grafana.extraConfigmapMounts` to `[]` to get Grafana's own branding back.
- Add `make branding-verify` (run by the `verify-branding` CI job) and `make branding-update`, which
  keep the hashed logo path in sync with the Grafana image and generate the pod annotation that
  rolls the deployment when a branding asset changes.

### Changed

- Upgrade grafana chart: 12.10.3 => 12.11.2
- Upgrade grafana (appVersion): 13.1.2 => 13.2.0

## [2.39.0] - 2026-08-07

### Changed

- Fix ABS config to not override AppVersion in Chart.yaml
- Upgrade grafana chart: 12.3.0 => 12.10.3
- Upgrade grafana (appVersion): 13.0.1 => 13.1.2
- Upgrade postgresql-cnpg: 18.3 => 18.4 — the rolling DB upgrade can cause ~5min of Grafana downtime.

### Removed

- The upstream chart no longer creates a `Role`/`RoleBinding` when `grafana.rbac.namespaced` is `false` (our default). Those objects were empty, sidecar permissions come from the `ClusterRole`.

## [2.38.0] - 2026-05-05

### Changed

- Upgrade grafana chart: 11.3.7 => 12.3.0 (Grafana 13 by default).
- Upgrade grafana (appVersion): 12.4.1 => 13.0.1.

## [2.37.0] - 2026-04-22

### Changed

- Upgrade grafana chart: 11.3.6 => 11.3.7
- Upgrade pg-cluster-recovery-test subchart: v0.4.1 => v0.5.0

### Fixed

- Make sure crossplane cannot delete Crossplane azure storage accounts/containers and s3 buckets.

## [2.36.2] - 2026-04-03

### Fixed

- Update recovery-test AWS IAM to support unique names

## [2.36.1] - 2026-04-01

### Fixed

- upgrade pg-cluster-recovery-test subchart: v0.4.0 => v0.4.1

## [2.36.0] - 2026-03-30

### Changed

- Upgrade grafana chart: 11.3.3 => 11.3.6
- upgrade pg-cluster-recovery-test subchart: v0.3.0 => v0.4.0

## [2.35.2] - 2026-03-30

### Fixed

- Fix Grafana Management Lifecycle Policy.

## [2.35.1] - 2026-03-17

### Changed

- Upgrade grafana chart: 11.2.3 => 11.3.3
- Upgrade grafana (appVersion): 12.4.0 => 12.4.1

## [2.35.0] - 2026-03-16

### Fixed

- Fix Azure storage management policy rule YAML structure for lifecycle policy.

## [2.34.0] - 2026-03-09

### Changed

- upgrade grafana chart: 11.2.2 => 11.2.3
- Add support for extracting tags from VsphereCluster and VCDCluster CRs in Crossplane
- Add `clusterProvider` field to support scenarios where cluster provider differs from storage provider (e.g., vsphere cluster with azure storage)
- Make Azure subscription ID overridable via `postgresqlCluster.crossplane.azure.subscriptionId` value (falls back to AzureCluster CR lookup if not provided)

## [2.33.1] - 2026-03-02

### Changed

- Improve CNPG templates.

### Fixed

- Fix crossplane azure container tags.

## [2.33.0] - 2026-03-02

### Changed

- upgrade grafana chart: 10.5.15 => 11.2.2
- upgrade grafana : 12.3.1 => 12.4.0

## [2.32.1] - 2026-03-02

### Fixed

- Fix Private endpoint conditions to not render when the installation is public

## [2.32.0] - 2026-03-02

### Added

- Add Crossplane Azure (CAPZ) support for automated Azure Storage Account and Blob Container provisioning for CNPG backups.

## [2.31.0] - 2026-02-24

### Added

- Add Crossplane AWS support for automated S3 bucket provisioning for CNPG backups.

### Changed

- migrated upstream helm chart to grafana-community

## [2.30.0] - 2026-02-12

### Changed

- Change team annotation in `Chart.yaml` to OpenContainers format (`io.giantswarm.application.team`).

## [2.29.1] - 2026-02-09

### Changed

- upgrade grafana chart: 10.3.1 => 10.5.15
- upgrade grafana : 12.3.0 => 12.3.1

## [2.29.0] - 2025-12-12

### Changed

- upgrade grafana chart: 10.1.4 => 10.3.1
- upgrade grafana : 12.2.1 => 12.3.0

## [2.28.5] - 2025-12-10

### Changed

- upgrade `pgClusterRecoveryTest` image tag: 17.5 => 18.1

## [2.28.4] - 2025-12-08

### Changed

- upgrade giantswarm/postgresql-cnpg image tag: 17.7 => 18.1

## [2.28.3] - 2025-12-08

### Fixed

- Set `postgresqlCluster.enabled` to `false` to fix the ATS ci job.

## [2.28.2] - 2025-12-04

### Fixed

- Only render plugin field of postgresql cluster if backup is enabled in the values.

## [2.28.1] - 2025-12-03

### Fixed

- Fix `grafana-postrgesql` CNP.

## [2.28.0] - 2025-12-03

### Added

- Add `postgresql` resources templates to allow the usage of a persistent db for grafana.

## [2.27.3] - 2025-11-20

### Changed

- upgrade pg-cluster-recovery-test subchart: v0.2.4 => v0.3.0

## [2.27.2] - 2025-11-06

### Changed

- upgrade grafana chart: 10.1.2 => 10.1.4
- upgrade grafana : 12.2.0 => 12.2.1

## [2.27.1] - 2025-10-22

### Changed

- upgrade grafana chart: 10.1.0 => 10.1.2
- upgrade pg-cluster-recovery-test subchart: v0.2.3 => v0.2.4

## [2.27.0] - 2025-10-14

### Changed

- upgrade grafana chart: 9.4.4 => 10.1.0
    - Changes how `.Values.alerting.file` alerts are handled - see https://github.com/grafana/helm-charts/tree/main/charts/grafana#to-1000 for more info.
    - upgrade grafana : 12.1.1 => 12.2.0

## [2.26.0] - 2025-09-01

### Changed

- upgrade grafana chart: 9.3.6 => 9.4.4
- upgrade grafana : 12.1.0 => 12.1.1

## [2.25.2] - 2025-08-27

### Changed

- upgrade pg-cluster-recovery-test subchart: v0.2.2 => v0.2.3

## [2.25.1] - 2025-08-27

### Changed

- upgrade pg-cluster-recovery-test subchart: v0.2.0 => v0.2.2
- upgrade grafana chart: 9.3.1 => 9.3.6

## [2.25.0] - 2025-08-07

### Changed

- upgrade grafana chart: 9.2.10 => 9.3.1
- upgrade grafana : 12.0.2 => 12.1.0

## [2.24.3] - 2025-07-29

### Changed

- Updated pg-cluster-recovery-test subchart: v0.1.6 => v0.2.0

## [2.24.2] - 2025-07-10

### Changed

- upgrade grafana chart: 9.2.1 => 9.2.10
- upgrade grafana : 12.0.0-security-01 => 12.0.2

## [2.24.1] - 2025-07-03

### Changed

- Updated pg-cluster-recovery-test subchart: v0.1.5 => v0.1.6

## [2.24.0] - 2025-06-30

### Changed

- Updated dependencies (pg-cluster-recovery-test subchart, architect and docker tags).

## [2.23.0] - 2025-06-05

### Added

- Add `pg-cluster-recovery-test` as chart dependency.

## [2.22.1] - 2025-05-28

### Changed

- upgrade grafana chart: 9.0.0 => 9.2.1
- upgrade grafana : 12.0.0 => 12.0.0-security-01

## [2.22.0] - 2025-05-09

### Changed

- upgrade grafana chart: 8.15.0 => 9.0.0
- upgrade grafana : 11.6.1 => 12.0.0

## [2.21.1] - 2025-05-09

### Changed

- upgrade grafana chart: 8.14.0 => 8.15.0

## [2.21.0] - 2025-04-30

### Changed

- upgrade grafana chart: 8.11.3 => 8.14.0
- upgrade grafana : 11.5.1 => 11.6.1

### Fixed

- Fix CNP apiversion and fix changelog and app version.

## [2.20.0] - 2025-04-07

### Changed

- upgrade grafana chart: 8.9.0 => 8.11.3

## [2.19.0] - 2025-02-06

### Changed

- upgrade grafana chart: 8.6.4 => 8.9.0
- upgrade grafana : 11.3.1 => 11.5.1

## [2.18.0] - 2024-12-03

### Changed

- Add Ingress dummy paths to block access to the `/swagger`, `/metrics`, and `/api/health` endpoints by default.
- upgrade grafana chart: 8.5.12 => 8.6.0

## [2.17.0] - 2024-11-07

### Changed

- upgrade grafana chart: 8.5.2 => 8.5.12
- upgrade grafana : 11.2.1 => 11.3.0

## [2.16.3] - 2024-10-08

### Fixed

- Attempt to fix CI builds on tags, take 2.

## [2.16.2] - 2024-10-07

### Fixed

- Attempt to fix CI builds on tags.

## [2.16.1] - 2024-10-07

### Fixed

- Fix CI jobs generating new releases

## [2.16.0] - 2024-10-07

### Changed

- upgrade grafana chart: 8.3.4 => 8.5.2
- upgrade grafana : 11.1.3 => 11.2.1

## [2.15.0] - 2024-08-19

### Changed

- Update tests for ats usage.

## [2.14.0] - 2024-08-13

### Changed

- upgrade grafana chart: 8.3.4 => 8.4.4
- upgrade grafana : 11.1.0 => 11.1.3

## [2.13.0] - 2024-07-15

### Changed

- upgrade grafana chart: 8.2.0 => 8.3.4
- upgrade grafana : 11.0.0 => 11.1.0

## [2.12.0] - 2024-06-13

### Changed

- upgrade grafana chart: 7.3.12 => 8.0.2
- upgrade grafana : 10.4.3 => 11.0.0

## [2.11.1] - 2024-06-12

### Changed

- upgrade grafana chart: 7.3.7 => 7.3.12
- upgrade grafana : 10.4.0 => 10.4.3

## [2.11.0] - 2024-03-19

### Changed

- upgrade grafana chart: 7.3.0 => 7.3.7
- upgrade grafana : 10.3.1 => 10.4.0

## [2.10.1] - 2024-02-19

### Fixed

- Fix `CiliumNetworkPolicy` to allow cluster ingress (for e.g. Prometheus).
- 
## [2.10.0] - 2024-02-09

### Changed

- upgrade grafana chart: 7.2.4 => 7.3.0
- upgrade grafana : 10.2.3 => 10.3.1

## [2.9.0] - 2024-01-23

### Changed

- upgrade grafana chart: 7.0.19 => 7.2.4
- upgrade grafana : 10.2.2 => 10.2.3

## [2.8.1] - 2024-01-23

### Fixed

- Fix `CiliumNetworkPolicy` to allow access to the internet (required to download plugins).

## [2.8.0] - 2024-01-23

### Added

- Add `CiliumNetworkPolicy`.

### Changed

- upgrade grafana chart: 7.0.11 => 7.0.19

## [2.7.1] - 2023-12-20

### Changed

- Configure `gsoci.azurecr.io` as the default container image registry.

## [2.7.0] - 2023-12-04

### Changed

- upgrade grafana chart: 7.0.1 => 7.0.11
- upgrade grafana : 10.1.5 => 10.2.2

## [2.6.0] - 2023-10-30

### Changed

- upgrade grafana chart: 6.58.7 => 7.0.1
- upgrade grafana : 10.0.3 => 10.1.5

## [2.5.0] - 2023-08-08

### Changed

- push grafana-app to cloud-director and vsphere collections.
- upgrade grafana chart: 6.56.4 => 6.58.7
- upgrade grafana: 9.5.2 => 10.0.3

## [2.4.1] - 2023-05-15

### Changed

- upgrade grafana chart: 6.56.1 => 6.56.4
- upgrade grafana: 9.5.1 => 9.5.2

## [2.4.0] - 2023-05-08

### Changed

- upgrade grafana chart: 6.55.1 => 6.56.1
- upgrade grafana: 9.4.7 => 9.5.1

### Removed

- Stop pushing to `openstack-app-collection`.

## [2.3.3] - 2023-04-27

### Changed

- upgrade grafana chart: 6.53.0 => 6.55.1

## [2.3.2] - 2023-04-17

### Changed

- upgrade grafana chart: 6.52.8 => 6.53.0

## [2.3.1] - 2023-04-06

### Changed

- upgrade grafana chart: 6.52.4 => 6.52.8
- upgrade grafana: 9.4.3 => 9.4.7

## [2.3.0] - 2023-03-27

### Changed

- upgrade grafana chart: 6.51.3 => 6.52.4
- upgrade grafana: 9.3.8 => 9.4.3

## [2.2.1] - 2023-03-07

### Changed

- upgrade grafana chart: 6.50.5 => 6.51.3
- upgrade grafana: 9.3.6 => 9.3.8

## [2.2.0] - 2023-01-30

### Changed

- upgrade grafana chart: 6.44.7 => 6.50.5
- upgrade grafana: 9.2.5 => 9.3.6

## [2.1.0] - 2022-11-28

### Changed

- Upgrade grafana upstream version.

## [2.0.2] - 2022-11-22

- pspUseAppArmor disabled

## [2.0.1] - 2022-11-21

- Push app to gcp-collection

## [2.0.0] - 2022-11-21

### Breaking change ⚠️

- You have to update your values.yaml by moving the whole content under a `grafana:` section. See default `values.yaml` for reference.

## [1.1.0] - 2022-09-22

- Upgrade upstream chart from version 6.31.0 to 6.37.0, and grafana from 9.0.1. to 9.1.9. This release includes a small set of breaking changes that you can check [here](https://grafana.com/docs/grafana/latest/release-notes/release-notes-9-1-0/#breaking-changes).

## [1.0.3] - 2022-08-09

### Changed

- New version to trigger deployment everywhere to fix grafana serviceMonitor.

## [1.0.2] - 2022-08-05

## [1.0.1] - 2022-06-24

### Fixed

- Fix incorrect podsecuritypolicy api version.

## [1.0.0] - 2022-06-24

### Changed

- Upgrade upstream chart from version 6.24.1 to 6.31.0, and grafana from 8.4.2 to 9.0.1. This release includes a small set of breaking changes that you can check [here](https://grafana.com/docs/grafana/latest/release-notes/release-notes-9-0-0/#breaking-changes).

This release also allows some existing values to be templetized (tpl function) and adds a bit more configurability options (e.g. network policies)

## [0.4.0] - 2022-04-04

### Changed

- Upgrade to version 6.24.1 of the upstream chart.

## [0.3.4] - 2022-03-31

### Fixed

- Add missing config annotation to the chart.

## [0.3.3] - 2022-03-31

### Fixed

- Rename app to grafana instead of grafana-app

## [0.3.2] - 2022-03-31

### Fixed

- Fix app name in circle ci.

## [0.3.1] - 2022-03-31

### Added

- Push to control plane catalogs.

## [0.3.0] - 2021-12-16

### Changed

- Upgrade Grafana to 8.3.2 to fix some CVEs including CVE-2021-43813 and CVE-2021-43798
- Disable app armor by default

## [0.2.1] - 2021-11-03

- Update app metadata

## [0.2.0] - 2021-03-15

Changed:

- Upgraded charts from [upstream](https://github.com/grafana/helm-charts/tree/main/charts/grafana)
- Upgraded Grafana image version to `7.4.3`

## [0.1.0-alpha1] - 2020-11-10

Added:

- initial import of upstream repo
- disabled AppArmor in PSP
- added test run with `kube-app-testing`
- images retagged for Giant Swarm registries
- simple functionality test to get login web page

[Unreleased]: https://github.com/giantswarm/grafana-app/compare/v2.45.0...HEAD
[2.45.0]: https://github.com/giantswarm/grafana-app/compare/v2.44.0...v2.45.0
[2.44.0]: https://github.com/giantswarm/grafana-app/compare/v2.43.0...v2.44.0
[2.43.0]: https://github.com/giantswarm/grafana-app/compare/v2.42.0...v2.43.0
[2.42.0]: https://github.com/giantswarm/grafana-app/compare/v2.41.0...v2.42.0
[2.41.0]: https://github.com/giantswarm/grafana-app/compare/v2.40.0...v2.41.0
[2.40.0]: https://github.com/giantswarm/grafana-app/compare/v2.39.0...v2.40.0
[2.39.0]: https://github.com/giantswarm/grafana-app/compare/v2.38.0...v2.39.0
[2.38.0]: https://github.com/giantswarm/grafana-app/compare/v2.37.0...v2.38.0
[2.37.0]: https://github.com/giantswarm/grafana-app/compare/v2.36.2...v2.37.0
[2.36.2]: https://github.com/giantswarm/grafana-app/compare/v2.36.1...v2.36.2
[2.36.1]: https://github.com/giantswarm/grafana-app/compare/v2.36.0...v2.36.1
[2.36.0]: https://github.com/giantswarm/grafana-app/compare/v2.35.2...v2.36.0
[2.35.2]: https://github.com/giantswarm/grafana-app/compare/v2.35.1...v2.35.2
[2.35.1]: https://github.com/giantswarm/grafana-app/compare/v2.35.0...v2.35.1
[2.35.0]: https://github.com/giantswarm/grafana-app/compare/v2.34.0...v2.35.0
[2.34.0]: https://github.com/giantswarm/grafana-app/compare/v2.33.1...v2.34.0
[2.33.1]: https://github.com/giantswarm/grafana-app/compare/v2.33.0...v2.33.1
[2.33.0]: https://github.com/giantswarm/grafana-app/compare/v2.32.1...v2.33.0
[2.32.1]: https://github.com/giantswarm/grafana-app/compare/v2.32.0...v2.32.1
[2.32.0]: https://github.com/giantswarm/grafana-app/compare/v2.31.0...v2.32.0
[2.31.0]: https://github.com/giantswarm/grafana-app/compare/v2.30.0...v2.31.0
[2.30.0]: https://github.com/giantswarm/grafana-app/compare/v2.29.1...v2.30.0
[2.29.1]: https://github.com/giantswarm/grafana-app/compare/v2.29.0...v2.29.1
[2.29.0]: https://github.com/giantswarm/grafana-app/compare/v2.28.5...v2.29.0
[2.28.5]: https://github.com/giantswarm/grafana-app/compare/v2.28.4...v2.28.5
[2.28.4]: https://github.com/giantswarm/grafana-app/compare/v2.28.3...v2.28.4
[2.28.3]: https://github.com/giantswarm/grafana-app/compare/v2.28.2...v2.28.3
[2.28.2]: https://github.com/giantswarm/grafana-app/compare/v2.28.1...v2.28.2
[2.28.1]: https://github.com/giantswarm/grafana-app/compare/v2.28.0...v2.28.1
[2.28.0]: https://github.com/giantswarm/grafana-app/compare/v2.27.3...v2.28.0
[2.27.3]: https://github.com/giantswarm/grafana-app/compare/v2.27.2...v2.27.3
[2.27.2]: https://github.com/giantswarm/grafana-app/compare/v2.27.1...v2.27.2
[2.27.1]: https://github.com/giantswarm/grafana-app/compare/v2.27.0...v2.27.1
[2.27.0]: https://github.com/giantswarm/grafana-app/compare/v2.26.0...v2.27.0
[2.26.0]: https://github.com/giantswarm/grafana-app/compare/v2.25.2...v2.26.0
[2.25.2]: https://github.com/giantswarm/grafana-app/compare/v2.25.1...v2.25.2
[2.25.1]: https://github.com/giantswarm/grafana-app/compare/v2.25.0...v2.25.1
[2.25.0]: https://github.com/giantswarm/grafana-app/compare/v2.24.3...v2.25.0
[2.24.3]: https://github.com/giantswarm/grafana-app/compare/v2.24.2...v2.24.3
[2.24.2]: https://github.com/giantswarm/grafana-app/compare/v2.24.1...v2.24.2
[2.24.1]: https://github.com/giantswarm/grafana-app/compare/v2.24.0...v2.24.1
[2.24.0]: https://github.com/giantswarm/grafana-app/compare/v2.23.0...v2.24.0
[2.23.0]: https://github.com/giantswarm/grafana-app/compare/v2.22.1...v2.23.0
[2.22.1]: https://github.com/giantswarm/grafana-app/compare/v2.22.0...v2.22.1
[2.22.0]: https://github.com/giantswarm/grafana-app/compare/v2.21.1...v2.22.0
[2.21.1]: https://github.com/giantswarm/grafana-app/compare/v2.21.0...v2.21.1
[2.21.0]: https://github.com/giantswarm/grafana-app/compare/v2.20.0...v2.21.0
[2.20.0]: https://github.com/giantswarm/grafana-app/compare/v2.19.0...v2.20.0
[2.19.0]: https://github.com/giantswarm/grafana-app/compare/v2.18.0...v2.19.0
[2.18.0]: https://github.com/giantswarm/grafana-app/compare/v2.17.0...v2.18.0
[2.17.0]: https://github.com/giantswarm/grafana-app/compare/v2.16.3...v2.17.0
[2.16.3]: https://github.com/giantswarm/grafana-app/compare/v2.16.2...v2.16.3
[2.16.2]: https://github.com/giantswarm/grafana-app/compare/v2.16.1...v2.16.2
[2.16.1]: https://github.com/giantswarm/grafana-app/compare/v2.16.0...v2.16.1
[2.16.0]: https://github.com/giantswarm/grafana-app/compare/v2.15.0...v2.16.0
[2.15.0]: https://github.com/giantswarm/grafana-app/compare/v2.14.0...v2.15.0
[2.14.0]: https://github.com/giantswarm/grafana-app/compare/v2.13.0...v2.14.0
[2.13.0]: https://github.com/giantswarm/grafana-app/compare/v2.12.0...v2.13.0
[2.12.0]: https://github.com/giantswarm/grafana-app/compare/v2.11.1...v2.12.0
[2.11.1]: https://github.com/giantswarm/grafana-app/compare/v2.11.0...v2.11.1
[2.11.0]: https://github.com/giantswarm/grafana-app/compare/v2.10.1...v2.11.0
[2.10.1]: https://github.com/giantswarm/grafana-app/compare/v2.10.0...v2.10.1
[2.10.0]: https://github.com/giantswarm/grafana-app/compare/v2.9.0...v2.10.0
[2.9.0]: https://github.com/giantswarm/grafana-app/compare/v2.8.1...v2.9.0
[2.8.1]: https://github.com/giantswarm/grafana-app/compare/v2.8.0...v2.8.1
[2.8.0]: https://github.com/giantswarm/grafana-app/compare/v2.7.1...v2.8.0
[2.7.1]: https://github.com/giantswarm/grafana-app/compare/v2.7.0...v2.7.1
[2.7.0]: https://github.com/giantswarm/grafana-app/compare/v2.6.0...v2.7.0
[2.6.0]: https://github.com/giantswarm/grafana-app/compare/v2.5.0...v2.6.0
[2.5.0]: https://github.com/giantswarm/grafana-app/compare/v2.4.1...v2.5.0
[2.4.1]: https://github.com/giantswarm/grafana-app/compare/v2.4.0...v2.4.1
[2.4.0]: https://github.com/giantswarm/grafana-app/compare/v2.3.3...v2.4.0
[2.3.3]: https://github.com/giantswarm/grafana-app/compare/v2.3.2...v2.3.3
[2.3.2]: https://github.com/giantswarm/grafana-app/compare/v2.3.1...v2.3.2
[2.3.1]: https://github.com/giantswarm/grafana-app/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/giantswarm/grafana-app/compare/v2.2.1...v2.3.0
[2.2.1]: https://github.com/giantswarm/grafana-app/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/giantswarm/grafana-app/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/giantswarm/grafana-app/compare/v2.0.2...v2.1.0
[2.0.2]: https://github.com/giantswarm/grafana-app/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/giantswarm/grafana-app/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/giantswarm/grafana-app/compare/v1.1.0...v2.0.0
[1.1.0]: https://github.com/giantswarm/grafana-app/compare/v1.0.3...v1.1.0
[1.0.3]: https://github.com/giantswarm/grafana-app/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/giantswarm/grafana-app/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/giantswarm/grafana-app/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/giantswarm/grafana-app/compare/v0.4.0...v1.0.0
[0.4.0]: https://github.com/giantswarm/grafana-app/compare/v0.3.4...v0.4.0
[0.3.4]: https://github.com/giantswarm/grafana-app/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/giantswarm/grafana-app/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/giantswarm/grafana-app/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/giantswarm/grafana-app/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/giantswarm/grafana-app/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/giantswarm/grafana-app/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/giantswarm/grafana-app/compare/v0.1.0-alpha1...v0.2.0
[0.1.0-alpha1]: https://github.com/giantswarm/grafana-app/releases/tag/v0.1.0-alpha1
