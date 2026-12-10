#### 0.6.0

- Virtualization: emulated VM nodes (QEMU on Debian/Ubuntu, WSL2 on Windows) that join the k3s cluster, and node selection for dry runs. Can be turned off with `controller.virtualization.enabled`.
- Moose API personal data analysis of input artifacts, with SotW CSV export.
- inLUMEN integration.
- Optional Keycloak authentication. Leaving `controller.keycloak.oauth2IssuerEndpoint` empty runs without login.
- API Tokens page and `secrets_manager.py` for the optional API keys.
- Carbontracker results load in the background and are cached.
- MinIO and PostgreSQL are part of the chart instead of the Bitnami subcharts. PostgreSQL uses the official `postgres` image. MinIO uses the community-maintained `pgsty/minio` and `pgsty/mc` images, because MinIO no longer publishes `minio/minio` images. sftpgo is removed.
- The Linux install script installs k3s with its bundled containerd and no longer installs Docker.
- Frontend refactoring and ESLint fixes.

#### 0.5.1

- NHRF example pipelines in `examples/nhrf/`.

#### 0.5.0

- Carbon emission and energy consumption per dry-run step, computed by a containerized Carbontracker service.

#### 0.4.8

- Fix for artifacts larger than 2 GB in the artifact browser.

#### 0.4.7

- The frontend uses the controller URL as the GraphQL URL (port 8087).

#### 0.4.6

- Fix for the frontend not reaching the controller because of a wrong port.
- Work-in-progress page for resource consumption and predicted scaling.

#### 0.4.5

- Visualization of resource consumption and predicted resource consumption (work in progress).

#### 0.4.4

- Fix for adding a registry secret to a workflow template.

#### 0.4.3

- Fixes for average memory consumption and log box height.

#### 0.4.2

- Updated display of overall dry-run metrics.

#### 0.4.1

- Shows current CPU and network usage instead of cumulative values.
- Workflow error messages appear at the top of the logs.

#### 0.4.0

- Upload and manage input artifacts in the artifact browser and use them as dry-run inputs.
- Upgraded to Skeleton v2 and SvelteKit v2.

#### 0.3.0

Rewrite of the SIM-PIPE tool using Kubernetes and Argo Workflow instead of Docker and a bespoke workflow engine. Check the [`ARCHITECTURE.md`](ARCHITECTURE.md) file for more details.

#### 0.2.0

Second release of the SIM-PIPE tool as documented in "Deliverable D3.3: Big Data Pipeline Definition and Simulation Tool v2".

#### 0.1.0

Initial release of the SIM-PIPE tool as documented in "Deliverable D3.2: Big Data Pipeline Definition and Simulation Tool v1". See https://datacloudproject.eu/resources/deliverables/d32-big-data-pipeline-definition-and-simulation-tool-v1 for further information.
