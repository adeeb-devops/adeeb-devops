# 30-Day Cloud, DevOps and AI Learning Roadmap

**For:** DevOps engineer with hands-on AWS, Kubernetes, Terraform, Ansible, CI/CD, Linux and observability experience  
**Daily time:** 2–3 hours  
**Outcome:** Three small, demonstrable portfolio projects—not a claim of mastery across every cloud or AI topic.

## The three portfolio projects

### Project 1 — Multi-cloud container launchpad

Deploy the same small containerized API to **Azure Container Apps** and **Google Cloud Run** using Terraform and GitHub Actions. Document AWS-to-Azure/GCP service mappings, use OIDC/workload federation where supported, and include cost-aware cleanup steps.

**Portfolio evidence:** architecture diagram, Terraform plan/apply notes, CI/CD run, deployment screenshots, and destroy instructions.

### Project 2 — Secure delivery pipeline

Create a GitHub Actions pipeline that tests and builds a container, scans the image and IaC, checks for leaked secrets, and publishes a software bill of materials (SBOM). Add a small GitOps lab with Argo CD on a local or low-cost Kubernetes environment.

**Portfolio evidence:** pipeline YAML, sample successful checks, a deliberately failing test/scan example, and a short explanation of each security gate.

### Project 3 — CloudOps AI incident investigator

Build a read-only troubleshooting workflow that receives a mock or test alert, gathers selected Prometheus metrics, Loki logs, Kubernetes events and recent deployment metadata, then asks an LLM to return an evidence-linked incident summary and safe next checks.

**Portfolio evidence:** architecture, sanitized sample incident, structured model output, evaluation cases, safety limits, and demo recording or screenshots.

> Keep project work in personal/test environments. Never commit secrets, production logs, customer data, state files, or unredacted incident details.

## Daily plan

| Day | Learn | Build and commit to GitHub |
|---|---|---|
| **1** | Define goals and project scope. Review your AWS strengths and identify what transfers to other clouds. | Create a `cloudops-ai-labs` working repo or organize the three projects as separate repos. Add README skeletons, issues/checklists, `.gitignore`, and a diagram placeholder. |
| **2** | Azure basics: subscription, resource group, regions, Entra ID and RBAC. | Make an AWS-to-Azure mapping table for identity, network, registry, compute and monitoring. |
| **3** | GCP basics: projects, IAM, service accounts, regions and billing. | Extend the mapping table to AWS, Azure and GCP. Add a cloud account setup guide. |
| **4** | VNet/VPC, firewall rules, private/public access and workload identity concepts. | Draw the Multi-cloud Launchpad architecture. Set billing alerts and document resource cleanup before provisioning. |
| **5** | Terraform provider configuration, variables, outputs, state and modules across providers. | Add independent `infra/azure` and `infra/gcp` folders. Run formatting and validation. |
| **6** | Azure Container Apps: container deployment, ingress, environment variables and managed identity. | Deploy a small test container manually, verify its health endpoint, then remove the test resources. |
| **7** | Google Cloud Run: container deployment, ingress, service identity and revisions. | Deploy the same test container, verify it and clean up. Note the key differences from Azure. |
| **8** | Terraform plans, drift, remote state basics and cost controls. | Provision and destroy the smallest useful test resources with Terraform. Document estimated cost assumptions and cleanup commands. |
| **9** | Container build and release design: tags, image provenance and non-root runtime. | Add a minimal API, health endpoint, Dockerfile, tests and local run instructions. |
| **10** | GitHub Actions: workflow triggers, jobs, artifacts and environment separation. | Build Project 2's CI: format/lint, unit tests and container build. Add status badge after the workflow passes. |
| **11** | Azure workload identity federation/OIDC for CI. | Configure a least-privilege deployment identity. Do not store a long-lived cloud key in GitHub secrets if federation is available. |
| **12** | GCP Workload Identity Federation for CI. | Configure a separate least-privilege identity and document the trust relationship. Avoid sharing credentials across environments. |
| **13** | DevSecOps gates: secret scanning, dependency checks, image scanning and IaC scanning. | Add one scanner at a time—such as Trivy for image/IaC checks and a secret scanner. Fix findings or document why a finding is accepted. |
| **14** | GitOps: desired state, reconciliation, drift and pull-based delivery. | Deploy the API to a local Kubernetes cluster with Argo CD. Demonstrate a Git change syncing to the test environment. |
| **15** | Supply-chain basics: SBOM, pinned actions, artifact retention and release notes. | Generate an SBOM, pin third-party actions to reviewed versions/SHAs, and finish Project 2's security-gate README. |
| **16** | Generative AI basics: models, inference, prompts, tokens, context and structured output. | Call a model from a small test program using an environment-provided secret. Add no key or real logs to Git. |
| **17** | Prompt design, tool calling and evaluation. Learn where LLMs can make unsupported claims. | Define a JSON response schema for an incident summary. Create five mock alert cases and expected evidence/limitations. |
| **18** | ML lifecycle and MLOps: data, training, evaluation, versioning, serving and monitoring. | Run one small MLflow experiment locally. Record a metric and model version; explain how this differs from an LLM API call. |
| **19** | Retrieval for runbooks: document chunking, search and grounding responses in source material. | Add a few short, fictional runbooks. Start with keyword retrieval; add vector retrieval only if it improves the test cases. |
| **20** | Agent workflow design: tool allow-lists, state, retries, budgets and approval boundaries. | Design the investigator as a bounded workflow. Expose only read-only tools and set query/time/result limits. |
| **21** | AIOps foundation: alert quality, baselines, anomaly detection and alert correlation. | Add a test service and a simulated high-error-rate alert using Prometheus/Alertmanager. Keep the normal alert path independent of AI. |
| **22** | Loki queries, useful labels, log windows and redaction. | Add a read-only log query tool. Redact secrets and limit the number of records sent to the model. |
| **23** | Kubernetes events, restarts, readiness and recent deployment context. | Add a read-only Kubernetes tool with narrow RBAC. Return evidence and links instead of running commands from model output. |
| **24** | Webhooks and workflow orchestration. | Build the incident webhook/orchestrator. Validate inputs and gather only the evidence needed for one alert type. |
| **25** | Grounded LLM analysis: cite observations, rank hypotheses and state missing data. | Generate structured summaries for the mock cases from Day 17. Require evidence for every hypothesis. |
| **26** | Evaluation, prompt injection, privacy, failure handling and human escalation. | Test wrong/missing data, malicious text inside logs, model timeout and invalid JSON. Add safe fallback and no-auto-remediation rules. |
| **27** | Azure deployment, app configuration and health verification. | Deploy the Multi-cloud Launchpad app to Azure through the CI workflow; capture a sanitized screenshot. |
| **28** | GCP deployment and revision/rollback concepts. | Deploy the same app to Cloud Run. Compare operational trade-offs with Azure in the README. |
| **29** | Observability and portfolio documentation. | Add a dashboard/screenshot, architecture diagrams, test results, cleanup steps, cost notes and a short demo walkthrough. Destroy billable test resources. |
| **30** | Review and explain the work clearly. | Update your GitHub profile and pin the completed repos. Publish only what is implemented; label anything unfinished as “in progress.” Prepare a 5-minute demo. |

## Suggested weekly checkpoints

- **Days 1–8:** multi-cloud foundation and the first deployment lab work.
- **Days 9–15:** secure CI/CD and GitOps project is demo-able.
- **Days 16–20:** AI, ML/MLOps and bounded-agent basics are documented.
- **Days 21–30:** AI incident investigator is tested, deployed in a safe demo environment and presented in the portfolio.

## Incident-investigator flow

```mermaid
flowchart LR
    A[Prometheus alert] --> B[Webhook orchestrator]
    B --> C[Read-only metrics query]
    B --> D[Read-only Loki log query]
    B --> E[Kubernetes events and status]
    B --> F[Recent deployment metadata]
    B --> G[Runbook search]
    C --> H[Redact and limit context]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I[LLM returns schema-validated summary]
    I --> J[Engineer reviews evidence and suggested checks]
```

The LLM recommends investigation steps. It does not get arbitrary shell access, write access to a cluster, permission to change infrastructure, or authority to remediate incidents without explicit human approval.

## Definition of done

- Each project has a clear README, architecture diagram, setup/test/cleanup steps and evidence screenshots.
- GitHub Actions runs tests and security checks. Secrets and cloud state are excluded from Git.
- Azure and GCP demo resources can be removed using documented steps.
- The AI investigator is read-only, grounded in retrieved evidence and tested against mock incidents.
- Any incomplete feature is labelled honestly. Do not claim production readiness from a learning lab.
