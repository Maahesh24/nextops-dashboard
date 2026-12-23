# Environments

App code is same for all environments. Only environment config, VM, URL and approval are separate. Build once, deploy same artifact Dev -> QA -> Prod.

| Environment | Branch | VM | URL | Pipeline stage |
|---|---|---|---|---|
| Dev (`environments/dev`) | `develop` | `dev-vm` (dev-nextops) | http://dev-nextops.example.com | DeployDev (auto, no approval) |
| QA (`environments/qa`) | `release/*` (e.g. `release/1.0.1`) | `qa-vm` (qa-nextops) | http://qa-nextops.example.com | DeployQA (QA approval) |
| Prod (`environments/prod`) | `main` | `prod-vm` (nextops) | http://nextops.example.com | DeployProd (manual approval) |
