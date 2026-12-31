<div align="center">
  <img src="assets/cloudops-banner.jpg" alt="Cloud, containers, automation and AI themed portfolio banner" width="100%" />

  # Sayed Adeeb
  ### DevOps Engineer · AWS · Kubernetes · Terraform · CI/CD · Observability

  [![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/adeeb-sayed-devops)
  [![GitHub](https://img.shields.io/badge/GitHub-adeeb--devops-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/adeeb-devops)
</div>

---

## About

I'm a DevOps Engineer focused on cloud infrastructure, Kubernetes, Infrastructure as Code, CI/CD automation and production reliability. I enjoy making deployments repeatable, systems observable and operational work safer through automation.

My experience includes AWS, containerized applications, Kubernetes, Terraform, Jenkins, GitHub Actions, Ansible, Grafana and Loki. I am currently expanding into Azure, Google Cloud, GitOps, DevSecOps, MLOps and AI-assisted incident investigation.

## Technology stack

<p>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform" />
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white" alt="Ansible" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana" />
  <img src="https://img.shields.io/badge/Loki-F5A800?style=for-the-badge&logo=grafana&logoColor=black" alt="Loki" />
</p>

**Also used:** Linux · Helm · Nginx · Git · Spinnaker · AppDynamics · Nagios · Kibana · Opsgenie

## Selected impact

- Built and operated production Kubernetes infrastructure with Terraform and Helm, with a focus on high availability.
- Automated build, test and deployment workflows with GitHub Actions; reported a 90% reduction in manual intervention.
- Used Grafana and Loki observability to help reduce incident MTTR by 30%.
- Applied multi-stage Docker builds that reduced container image size by 40%.
- Supported production services with a reported 99.9% uptime and resolved infrastructure bottlenecks.

## Portfolio projects — 30-day build plan

These are the projects I am building next. Each will be marked complete only after its implementation and README are published.

| Project | What it demonstrates | Status |
|---|---|---|
| **Multi-cloud container launchpad** | Terraform and GitHub Actions deployment to Azure Container Apps and Google Cloud Run, with identity federation and cleanup notes. | Planned |
| **Secure delivery pipeline** | CI testing, container and IaC scanning, secret checks, SBOM generation and a small Argo CD GitOps lab. | Planned |
| **CloudOps AI incident investigator** | Read-only evidence gathering from Prometheus, Loki and Kubernetes, followed by an evidence-linked LLM incident summary. | Planned |

[![Open the 30-day roadmap](https://img.shields.io/badge/30--Day_Learning_Roadmap-Read_the_plan-7C3AED?style=for-the-badge&logo=readthedocs&logoColor=white)](30-day-learning-roadmap.md)

### Incident-investigator architecture

```mermaid
flowchart LR
    A[Prometheus alert] --> B[Webhook orchestrator]
    B --> C[Metrics query]
    B --> D[Loki log query]
    B --> E[Kubernetes read-only status]
    B --> F[Recent deployment metadata]
    B --> G[Runbook search]
    C --> H[Redact and limit evidence]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I[LLM: structured hypotheses and checks]
    I --> J[Engineer reviews evidence]
```

**Safety boundary:** the planned AI workflow is read-only. It will not receive arbitrary shell or cluster-write access. Any future remediation step will require an explicit human approval.

## Existing repositories

- [MLOps for DevOps Engineers](https://github.com/adeeb-devops/mlops-for-devops) — project-based MLOps learning guide.
- [Real-World DevOps Projects](https://github.com/adeeb-devops/devops-projects) — practical project collection.
- [Terraform Zero to Hero](https://github.com/adeeb-devops/terraform-in-7-Days) — Terraform learning material.
- [Jenkins Notes](https://github.com/adeeb-devops/jenkins) — Jenkins CI/CD notes.

## GitHub activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=adeeb-devops&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub statistics card" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=adeeb-devops&layout=compact&theme=tokyonight&hide_border=true" alt="Most used languages card" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=adeeb-devops&theme=tokyo-night&hide_border=true&area=true" alt="GitHub contribution activity graph" width="100%" />
</p>

## Experience

- **DevOps Engineer — Tech Immortals** · Aug 2024–Present
- **Associate DevOps Engineer — Amvotech Solutions Inc** · Mar 2023–May 2024
- **Hadoop Admin — Future Focus Infotech** · Apr 2022–Sep 2022

## Certifications

- [AWS Certified Solutions Architect – Associate](https://www.credly.com/badges/4c3c4769-8eb2-4832-ad5d-cb92cb51a5dd/linked_in_profile) · 2025
- [One Million Prompters — Dubai Future Foundation](https://omp.dub.ai/certificate/nZFDae1Vtq4f) · 2025
- [Hadoop Big Data Level 1 — IBM](https://www.credly.com/go/uLz8oj7y) · 2021

## Currently learning

Azure · Google Cloud · GitOps · DevSecOps · MLOps · AIOps · Agentic workflows for human-reviewed incident investigation

---

<sub>Project statuses reflect current progress. Learning projects are identified as planned until they are implemented and documented.</sub>
