# taskflow-node

# TaskFlow: a Node.js API taken from code to Azure with CI/CD

A small to-do REST API, used to practise the full DevOps path on Microsoft Azure: Git workflow, Docker, a container registry, hosting, secrets, CI/CD, monitoring and Infrastructure as Code.

> The Azure resources were deleted after the lab to avoid cost. Everything can be rebuilt from this repo.

## Architecture

```
Developer ── git push / PR ──► GitHub ──► GitHub Actions (OIDC login, no stored password)
                                             │ 1. npm test
                                             │ 2. az acr build  (Docker image)
                                             ▼
                              Azure Container Registry (ACR)
                                             │ 3. az containerapp update
                                             ▼
                              Azure Container Apps ──► public HTTPS URL
                                   │  Managed Identity
                                   ▼
                              Azure Key Vault (secrets)

Logs ──► Log Analytics ──► Azure Monitor alert ──► action group (email)
Bicep (infra/main.bicep) creates the registry, environment, app and logs from code
```

## API

| Method | Path | Description |
|---|---|---|
| GET | `/` | Home message |
| GET | `/health` | Health check, returns `{"status":"ok"}` |
| GET | `/tasks` | List tasks |
| POST | `/tasks` | Create a task, body `{"title": "..."}` |

Tasks are stored in memory. A database is a planned next step.

## Azure resources and why

| Resource | Why I used it |
|---|---|
| Resource group | One folder for the project, deleted in one command |
| Container Registry (ACR) | Private storage for the Docker image |
| Container Apps environment and app | Runs the container with a public URL, scales to zero when idle |
| Log Analytics workspace | Collects app logs, queried with KQL |
| Storage account (Blob) | Practised containers, SAS links and a static website |
| Key Vault | Keeps secrets out of code |
| Managed Identity and RBAC | The app reads Key Vault without a password, with least privilege (Key Vault Secrets User) |
| Azure Monitor alert and action group | Email notification when requests exceed a threshold |

## CI/CD

`.github/workflows/deploy.yml`
- **Pull request:** runs `npm test` only.
- **Push to `main`:** runs tests, then logs in to Azure with **OIDC**, builds the image in ACR tagged with the commit SHA, and updates the Container App.
- No Azure password is stored. A federated credential trusts only this repository's `main` branch.

## Infrastructure as Code

`infra/main.bicep` deploys the Log Analytics workspace, registry, Container Apps environment and Container App.

```bash
az group create -n rg-taskflow-bicep -l centralindia
az deployment group create -g rg-taskflow-bicep -f infra/main.bicep
```

## Run locally

```bash
npm install
npm test
npm start      # http://localhost:3000
```

## What I learned and fixed

- Resource providers must be registered on a new subscription (`MissingSubscriptionRegistration`).
- Owner does not grant access to data inside Storage or Key Vault, so a data role is needed.
- RBAC role assignments take 1-2 minutes to apply.
- GitHub's OIDC subject now includes numeric owner and repository IDs, so the federated credential must match exactly (`AADSTS700213`).
- A subscription can have only one Container Apps environment, which is a quota limit.
- Delete resource groups after each lab to control cost.

## Screenshots

Add these under `docs/images/` and link them here:
- Resource group with all resources
- App running (`TaskFlow v2 deployed by GitHub Actions`)
- Green GitHub Actions run
- Fired Azure Monitor alert
- Bicep deployment result

## Next steps

Networking (VNet, subnets, NSG), a database with Key Vault, Azure Functions and Service Bus, a Python version, and AKS.
