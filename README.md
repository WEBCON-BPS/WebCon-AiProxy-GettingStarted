# WEBCON AI Proxy — Self-Hosted Getting Started

Ready-to-run samples for deploying a **self-hosted [WEBCON AI Proxy](https://hub.docker.com/r/webconbps/aiproxy)**
with **mutual TLS**: on Azure with secrets in **Azure Key Vault**, fully local on **Docker Desktop**,
or on **Kubernetes** (Docker Desktop or AKS) with the public Helm chart. Each subdirectory is a
complete, **disposable, one-command** deployment for a specific compute target.

## Scenarios

| Scenario | What it deploys | Best for |
|---|---|---|
| [**AzureContainerInstances**](AzureContainerInstances/) | AI Proxy on **Azure Container Instances** (public mTLS endpoint) + **Key Vault** + an optional dedicated **Azure AI Foundry** (chat + embedding models), all in one resource group | Fast cloud evaluation / demo, and debugging the **WEBCON Portal ↔ AI Proxy mTLS** handshake |
| [**DockerDesktop**](DockerDesktop/) | AI Proxy on **local Docker Desktop** (mTLS) connected to **OpenAI**, with **no Key Vault**; secrets in local files | Running the proxy entirely on a dev machine, with no Azure account |
| [**Kubernetes**](Kubernetes/) | AI Proxy installed with the public **Helm chart** `webconbps/webcon-aiproxy` on the current `kubectl` context (**Docker Desktop Kubernetes** locally, or **AKS**), OpenAI, secrets in Kubernetes Secrets | Trying the Helm-based deployment locally first, then the same values on AKS |

> More compute targets (e.g. a VM-based, fully network-private variant) can be added as sibling
> folders following the same pattern.

All scenarios default to **`2027.1.30.84`**. Changes since the 2026.2.x images that affect these samples:

- **Default models replaced.** `gpt-4o-mini` is being retired (OpenAI: 2027-01-14, Azure: 2027-04-14), and so
  is Whisper (`whisper-1` in OpenAI and `whisper` in Azure: 2027-02-26). The samples now use `gpt-6-luna`, and
  `gpt-transcribe` for transcription with OpenAI. **An existing deployment keeps its own
  `aiconfiguration.json`, so change the model names there too.**
- **Models are matched to the task.** A model without an `AudioModel`, `ImageModel`, `EmbeddingModel` or
  `TextModel` section is no longer listed or used for the corresponding operations. The Azure sample has no
  `AudioModel`, because it deploys no speech model.
- **Update AI Proxy before WEBCON.** Newer WEBCON versions keep the AI Agent and AI Concierge session state
  themselves and need an AI Proxy that supports it.
- **Data at the provider.** OpenAI and Azure OpenAI calls are sent with response storage disabled, and error
  logs no longer contain prompts or file names. The daily cleanup removes only files older than 24 hours;
  earlier images removed every file in the OpenAI / Azure OpenAI account. Use a dedicated account or
  project either way.
- **.NET 10 on Ubuntu 24.04** instead of .NET 8 on Debian. The ports, the paths and the non-root user
  (UID 1654) are unchanged. This matters only if you build your own image on top and install Debian packages.
- **`/token` with an empty client id or secret** returns `400 invalid_client` in client id/secret mode
  (previously `401`). With mTLS both may still be empty.

The `aiconfiguration.json` schema is the same as in 2026.2.x. When you upgrade from **2026.2.135.35 or
older** with Key Vault, also rename the certificate setting; see
[How it works](AzureContainerInstances/README.md#how-it-works) in the ACI scenario.

## Common prerequisites

- **OpenSSL**, required by all scenarios. If it is not on `PATH`, the deploy scripts fall back to the
  copy bundled with **Git for Windows**.
- **Docker** (running) for AzureContainerInstances and DockerDesktop.
- **kubectl** and **Helm 3.8+** for Kubernetes.
- **Azure CLI** logged in (`az login`) as **Owner** on the target subscription, for
  **AzureContainerInstances** (and to create an AKS cluster).

The container image is pulled from the public Docker Hub repo
[`webconbps/aiproxy`](https://hub.docker.com/r/webconbps/aiproxy) and the chart from
[`webconbps/webcon-aiproxy`](https://hub.docker.com/r/webconbps/webcon-aiproxy). No source build or
private registry login is required.

Open a scenario folder and follow its `README.md` for the full guide.

## ⚠️ These are sandboxes, not production templates

Self-signed certificates, default access keys, public container endpoints. Use them to learn and
demo; harden (real certs/CA, private networking, key rotation, monitoring) before any production use.
Generated certificates and private keys stay local. They are excluded from git by `.gitignore` and
must never be committed.
