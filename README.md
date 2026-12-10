<p align="center"><img width=50% src="./docs/logo/sim-pipe_logo.png"></p>

[![GitHub Issues](https://img.shields.io/github/issues/DataCloud-project/SIM-PIPE.svg)](https://github.com/DataCloud-project/SIM-PIPE/issues)
[![License](https://img.shields.io/badge/license-Apache2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

# SIM-PIPE

SIM-PIPE generates and simulates a deployment configuration for the final deployment that conforms to the hardware requirements and includes any additional necessary middleware inter-step communication code. Finally, the tool provides a pipeline testing functionality, including a sandbox for evaluating individual pipeline step performance, and a simulator to determine the performance of the overall Big Data pipeline. Specifically, SIM-PIPE provides the following high-level features:

-	Deploying each step of a pipeline and running it in a sandbox by providing sample input
-	Evaluating pipeline step performance by recording and analysing metrics about its execution in order to identify bottlenecks and steps to be optimized
-	Identification of resource requirements for pipeline by calculating step performance per resource used

**Current release: [0.6.0](https://github.com/DataCloud-project/SIM-PIPE/releases/tag/0.6.0).** All versions are listed on the [releases page](https://github.com/DataCloud-project/SIM-PIPE/releases) and changes in [CHANGELOG.md](CHANGELOG.md).

## Quick installation

Supported by the scripts: Debian/Ubuntu (k3s) and macOS (Colima). For other distros, use the manual Helm flow in the Kubernetes section.

```bash
python3 install.py
python3 start.py
```

What these do:
- `install.py`: installs the missing tools and exits early when kubectl, helm and argo are already installed (`--force` runs it anyway).
  - On Debian/Ubuntu it installs Ansible, then k3s (with its bundled containerd), helm, argo CLI and socat through Ansible. It then prompts for the optional SIM-PIPE secrets (see `secrets_manager.py`) and installs the Helm chart with [charts/simpipe/values.yaml](charts/simpipe/values.yaml). Docker is not installed.
  - On macOS it installs kubectl, Colima, helm, argo CLI, Docker and docker-buildx with brew.
- `start.py`: runs `install.py`, starts Colima with Kubernetes on macOS, waits for the cluster, installs or upgrades the Helm chart with [charts/simpipe/values.yaml](charts/simpipe/values.yaml) and waits for the SIM-PIPE pods.

Important:
- Set `KUBECONFIG` to point to your cluster. The scripts fall back to `~/.kube/config` or `/etc/rancher/k3s/k3s.yaml` if they exist.
- On Linux, k3s writes `/etc/rancher/k3s/k3s.yaml` with mode `0644` and the installer links it to `~/.kube/config`. If that file is not readable, `install.py` asks before running `sudo chmod 644` on it. The scripts do not add you to the `docker` group.

### Local startup without Keycloak
If you want to run SIM-PIPE locally without Keycloak, set the following in [charts/simpipe/values.yaml](charts/simpipe/values.yaml):

```yaml
controller:
  keycloak:
    # Use an empty string (or remove the field) to run in dev mode.
    oauth2IssuerEndpoint: ""
```

This disables authentication for the controller.

### Local setup without virtualization support
If you want to run SIM-PIPE without virtualization support, disable it separately with:

```yaml
controller:
  virtualization:
    enabled: false
```

Port-forward helper (optional, local dev):
```bash
python3 forwarding.py
```

## Quick Start using the GUI

After starting SIM-PIPE and while running the `python3 forwarding.py` script, browse to http://localhost:8088/ to access the SIM-PIPE GUI.

## Quick Start in command line

Build the hello-world software container image locally. The example uses `imagePullPolicy: Never`, so the image must be in the cluster's own image store.

On macOS with Colima, Kubernetes uses the Docker runtime, so a Docker build is enough:

```bash
docker buildx build -t hello-world examples/hello-world
# or (if the previous command fails)
docker-buildx build -t hello-world examples/hello-world
```

On Linux, k3s uses containerd and `install.py` does not install Docker. Build the image with a Docker installation of your own and import it into k3s:

```bash
docker buildx build -t hello-world:latest examples/hello-world
docker save hello-world:latest | sudo k3s ctr images import -
```

Run the hello-world pipeline:

```bash
argo submit --watch examples/hello-world/hello-world.yaml
```

Check the logs of the hello-world pipeline:

```bash
argo logs @latest
```

## Advanced installation

### macOS Installation

Requires [brew](https://brew.sh/) first. `python3 start.py` installs the tools with brew, starts Colima with Kubernetes in a `simpipe` profile (4 CPUs and 6 GB of memory by default, change with `--cpu` and `--memory`) and installs or upgrades the chart with the bundled values. Colima's `--activate` makes the `simpipe` profile the current Docker and Kubernetes context.

On macOS the scripts do not prompt for the optional Moose API secrets. Create them when you need them with:

```bash
python3 -c "from secrets_manager import ensure_secrets; ensure_secrets()"
```

### Linux (Debian/Ubuntu)

`python3 install.py` installs Ansible, k3s (with containerd), helm, argo CLI and socat, prompts for the optional SIM-PIPE secrets and installs the Helm chart using your `KUBECONFIG` (falling back to `~/.kube/config` or `/etc/rancher/k3s/k3s.yaml` if present). Ansible asks for your sudo password. `python3 start.py` installs or upgrades the chart and waits for the pods, but does **not** start k3s for you. Start it manually if it is down.

If you prefer manual Ansible steps:
```bash
sudo ansible-galaxy install -r ./ansible/requirements.yaml --roles-path ./ansible/roles
sudo ansible-playbook -i localhost, -c local -b -K ./ansible/install-everything.yaml
sudo ansible-playbook -i localhost, -c local -b -K ./ansible/install-simpipe.yaml
```

### Kubernetes Installation

You can install SIM-PIPE on any [Kubernetes](https://kubernetes.io) cluster using the [Helm](https://helm.sh) chart in the `charts/simpipe` folder or a released helm chart using the [oci registry](https://helm.sh/docs/topics/registries/) at `oci://ghcr.io/datacloud-project/simpipe`.

Please note that it is recommended to use a clean Kubernetes cluster for the installation.

SIM-PIPE is developed on the [K3S distribution](http://k3s.io). The default configuration
uses the `default` namespace and has opiniated settings for [Argo Workflow](https://argoproj.github.io/workflows/) and the various secrets and role bindings.

You may want to change the configuration of the Helm chart to match your needs. If installing manually, create the required secrets first (see `secrets_manager.py`), then apply the chart with the bundled values file:

```bash
# Using the latest release
helm install simpipe oci://ghcr.io/datacloud-project/simpipe --version 0.6.0 -f charts/simpipe/values.yaml
# or using the local folder
helm install simpipe ./charts/simpipe -f charts/simpipe/values.yaml
```

Chart defaults to note (edit in [charts/simpipe/values.yaml](charts/simpipe/values.yaml)):
- Controller listens on port 9000; Argo endpoint `http://simpipe-argo-workflows-server:2746/`. With `controller.virtualization.enabled: true` (the default) the controller runs privileged with host mounts for `/dev/kvm`, `/dev/net/tun` and `/proc`.
- MinIO enabled with default creds `simpipe/simpipe1234`, buckets `artifacts`, `logs`, `registry`. It uses the community-maintained `pgsty/minio` image, because MinIO no longer publishes `minio/minio` images.
- Carbontracker, cadvisor bridge, and Argo Workflows enabled by default. Change or secure before exposing externally.

### Windows Installation

SIM-PIPE runs everywhere as long as it runs [Linux](https://kernel.org). If you are using Windows, you can install SIM-PIPE using the [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/en-gb/windows/wsl/) in its second version ([WSL2](https://learn.microsoft.com/en-gb/windows/wsl/compare-versions)). Then you can select a [Debian](https://www.debian.org) based Linux distribution and proceed as normal.

You may have to run the following instructions to make Docker work: https://github.com/microsoft/WSL/issues/6655#issuecomment-1142933322 The installation script attempts to fix it for you.

## Architecture

Please consult the [`ARCHITECTURE.md`](ARCHITECTURE.md) document for more details on the SIM-PIPE architecture.

## Security

SIM-PIPE is designed to only allow trusted users to deploy pipelines.

**DO NOT** expose the SIM-PIPE API to the public Internet without authorising and authentifying your users.

The default installation of SIM-PIPE **IS NOT** secure.
You need to configure the authentication and authorisation mechanisms yourself.

In practice, SIM-PIPE is better to run on your local machine. When port forwarding,
make sure you do not expose the SIM-PIPE API to an untrusted network.
The defaults are set to localhost only.

## Keycloak Authentication

SIM-PIPE uses [Keycloak](https://www.keycloak.org/) for user authentication. The controller verifies JWTs on every GraphQL request; the frontend performs an OIDC PKCE login flow in the browser.

### What happens without Keycloak

If `controller.keycloak.oauth2IssuerEndpoint` is left **empty** in `values.yaml`, the controller runs in **dev mode**: all requests are accepted without a token and are attributed to a fixed local user (`sub = "local"`). The frontend automatically skips the login screen — `KEYCLOAK_ENABLED` is derived from `oauth2IssuerEndpoint` by the Helm template, so there is no separate toggle to forget.

### Required Keycloak clients

Create two clients in your realm:

| Client | Type | Grant | Purpose |
|---|---|---|---|
| `sim-pipe-web` | Public | Standard flow + PKCE | Browser login via the frontend |
| `sim-pipe` | Confidential | Client Credentials | API/script access (curl, Apollo Sandbox) |

**`sim-pipe-web` settings:**
- Client authentication: Off (public)
- Standard flow: ✅ Enabled
- Valid Redirect URIs: `<frontend-url>/*` (e.g. `http://localhost:8088/*`)
- Web Origins: `<frontend-url>` (e.g. `http://localhost:8088`)
- PKCE: `S256` or blank (the frontend always sends a code challenge)

**Token claims required** (both clients): the access token must contain `sub` (UUID, valid Kubernetes label value) and `preferred_username` (string). Add a `preferred_username` mapper to `sim-pipe` if Client Credentials tokens omit it.

### The one place to configure everything — `values.yaml`

All Keycloak settings flow from [`charts/simpipe/values.yaml`](charts/simpipe/values.yaml). **`oauth2IssuerEndpoint` is the single on/off switch** — setting it enables auth on the controller and automatically enables the login screen in the frontend. Edit these blocks and run `helm upgrade`:

```yaml
controller:
  keycloak:
    # Single on/off switch
    # Leave empty for dev mode (no auth).
    # Format: https://<keycloak-host>/realms/<realm-name>
    oauth2IssuerEndpoint: "https://keycloak.example.com/realms/myrealm"

frontend:
  keycloak:
    url: "https://keycloak.example.com"
    realm: "myrealm"
    clientId: "sim-pipe-web"
```

After editing, apply with:
```bash
helm upgrade --install simpipe ./charts/simpipe
```

> **Note:** `oauth2IssuerEndpoint` must be reachable by the controller pod. `localhost` inside a pod refers to the pod's own loopback, not the host machine. If Keycloak runs on the host (e.g. local development), use the node/host IP: `http://<node-ip>:9093/realms/<realm>`.

### Fallback defaults baked into the frontend build

[`frontend/src/lib/config.ts`](frontend/src/lib/config.ts) has fallback defaults used when the runtime ConfigMap values are absent:

| Variable | Fallback default |
|---|---|
| `KEYCLOAK_REALM` | `user-authentication` |
| `KEYCLOAK_CLIENT_ID` | `sim-pipe-web` |
| `KEYCLOAK_URL` | *(none — must be set via Helm or env)* |

These fallbacks are only relevant when running the frontend outside Kubernetes (e.g. `npm run dev`). For Kubernetes deployments, `values.yaml` is the authoritative source.

### Accessing the GraphQL API with a token (curl / Apollo Sandbox)

Use the `sim-pipe` confidential client (Client Credentials grant) to get a token for direct API access:

```bash
# 1. Get a token
TOKEN=$(curl -s -X POST \
  https://keycloak.example.com/realms/myrealm/protocol/openid-connect/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" \
  -d "client_id=sim-pipe" \
  -d "client_secret=<your-secret>" \
  | jq -r .access_token)

# 2. Call the GraphQL API
curl -X POST http://localhost:8087/graphql \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"query":"{ ping }"}'
```


## Secrets and API tokens
SIM-PIPE reads a small set of Kubernetes secrets from the `default` namespace. Create them when you want to enable the related integrations.

| Purpose | Secret name | Secret key(s) | Example command |
|---|---|---|---|
| Moose API access | `simpipe-moose-api` | `MOOSE_API_KEY` | `kubectl create secret generic simpipe-moose-api --from-literal=MOOSE_API_KEY='<your-moose-api-key>'` |
| OpenRouter API access | `simpipe-openrouter-api` | `OPENROUTER_API_KEY` | `kubectl create secret generic simpipe-openrouter-api --from-literal=OPENROUTER_API_KEY='<your-openrouter-key>'` |
| inLUMEN client credentials | `simpipe-inlumen` | `INLUMEN_CLIENT_SECRET` | `kubectl create secret generic simpipe-inlumen --from-literal=INLUMEN_CLIENT_SECRET='<your-inlumen-client-secret>'` |
| inLUMEN LLM API key | `simpipe-inlumen-llm` | `INLUMEN_LLM_API_KEY` | `kubectl create secret generic simpipe-inlumen-llm --from-literal=INLUMEN_LLM_API_KEY='<your-llm-api-key>'` |
| K3s cluster credentials for virtualization | `k3s-cluster-secret` | `token`, `K3S_SERVER_IP` | `kubectl create secret generic k3s-cluster-secret --from-literal=token='<k3s-node-token>' --from-literal=K3S_SERVER_IP='<k3s-server-ip>'` |

Notes:
- The helper script [secrets_manager.py](secrets_manager.py) can create the Moose/OpenRouter secrets for you and also tries to create `k3s-cluster-secret` after K3s is installed.
- The inLUMEN client ID is configured in [charts/simpipe/values.yaml](charts/simpipe/values.yaml); the secret value itself belongs in the Kubernetes secret above.
- If you do not need a feature, you can skip the corresponding secret and the related functionality remains disabled.

## Contributing

Before raising a pull request, please read our [contributing guide](CONTRIBUTING.md).

## Core development team

* [Nikolay Nikolov](https://github.com/nvnikolov)
* [Antoine Pultier](https://github.com/fungiboletus)
* [Aleena Thomas](https://github.com/AleenaThomas-gh)
* [Brian Elvesæter](https://github.com/elvesater)
* [Gøran Brekke Svaland](https://github.com/goranbs)

## License

SIM-PIPE is released as open source software under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
