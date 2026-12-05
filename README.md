# Azure DevOps & GitHub PAT Token Expiry Monitor

Audits Personal Access Tokens (PATs) for approaching expiration (`<= 14 days`) and flags overly broad `full_access` tokens so teams rotate or migrate to OIDC before pipelines stall.

![Architecture & Pipeline Flow](./docs/architecture-pipeline-flow.svg)

## Run Locally
```powershell
node tests/test-pat.js
./scripts/Monitor-PatExpiry.ps1 -DryRun
```

- [High-Level Design (HLD)](./docs/HLD.md)
- [Low-Level Design (LLD)](./docs/LLD.md)
