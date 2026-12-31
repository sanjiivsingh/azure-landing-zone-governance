# Azure Landing Zone Governance — Operational Runbook

## 1. Overview
Custom Azure Policy definitions, Policy Set initiatives, tag inheritance, region guardrails, and compliance baselines.

## 2. Pre-Flight Validation
```bash
terraform init -backend=false
terraform fmt -check -recursive
terraform validate
```
Also see [docs/deployment-guide.md](deployment-guide.md), [docs/operations.md](operations.md), and [docs/troubleshooting.md](troubleshooting.md).

## 3. Rollout & Compliance Remediation
1. Deploy new policies in `Audit` / `DoNotEnforce` mode first when onboarding existing subscriptions.
2. Trigger Azure Policy compliance scan (`az policy state trigger-scan`) after assignment.
3. Remediate non-compliant resources via `Modify` / `DeployIfNotExists` remediation tasks before switching to `Deny`.
