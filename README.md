# Rodrigo Lira — Cloud DevSecOps Engineer

> **Engenheiro de Plataforma/Cloud DevSecOps** com foco em **AWS, Kubernetes, Terraform, GitOps e Segurança na Esteira**.  
> Experiência em **landing zones multi-conta**, **plataformas GitOps (ArgoCD/Flux)**, **pipelines DevSecOps completas** (SAST/DAST/SCA/Container/IaC), **observabilidade full-stack** (Prometheus/Grafana/Loki/Tempo/Pyroscope) e **automação de conformidade** (OPA/Rego, Checkov, Trivy).  
> 📍 São Paulo/SP — Disponível para híbrido/remoto | 📧 rodrigolira94@gmail.com | [LinkedIn](https://linkedin.com/in/rodrigo-lira-437a01210)

---

## 🛠 Stack Principal

| Domínio | Tecnologias |
|---------|-------------|
| **Cloud** | AWS (Organizations, Control Tower, VPC, EKS, RDS, S3, IAM, Security Hub, GuardDuty, Config, CloudTrail, Systems Manager) |
| **IaC** | Terraform/OpenTofu (modules, workspaces, remote state, drift detection), Terragrunt |
| **Kubernetes** | EKS, Kind, K3s, Helm, Kustomize, ArgoCD, Flux, Gateway API, Cilium, Cert-Manager, External-DNS |
| **GitOps** | ArgoCD App-of-Apps, Flux Toolkit, Renovate, Image Reflector/Automation, SealedSecrets, SOPS |
| **CI/CD** | GitHub Actions (reusable workflows, matrix, environments, OIDC), GitLab CI, Pipeline-as-Code |
| **DevSecOps** | Semgrep, Checkov, Trivy, Syft/Grype, OWASP ZAP, Cosign/Sigstore, SBOM (SPDX/CycloneDX), OPA/Gatekeeper, Kyverno |
| **Observabilidade** | Prometheus, Grafana (Mimir/Loki/Tempo/Pyroscope), Alertmanager, Cortex/Thanos, OpenTelemetry, SLO/SLI dashboards |
| **Config Mgmt** | Ansible (roles, collections, AWX), Packer (AMI baking) |
| **Scripting/Automação** | Bash, Python (boto3, kubernetes-client), Go (operators, controllers) |
| **Segurança/Compliance** | AWS Security Hub, GuardDuty, Config Rules, IAM Access Analyzer, CIS Benchmarks, PCI-DSS/LGPD controls |

---

## 🚀 Projetos Âncora (Portfólio)

### 1. **[aws-landing-zone](https://github.com/liraa021/aws-landing-zone)** — Terraform Enterprise Landing Zone
> **Multi-account AWS Foundation** — VPC (3-tier, TGW, endpoints), IAM (permission boundaries, OIDC), Security Hub/GuardDuty/Config centralized, CloudTrail/Config/Access Logs para S3 + Athena, Backup Vault cross-account, drift detection via Lambda+EventBridge.  
> **Stack:** Terraform + Terragrunt, Terratest, GitHub Actions (plan/apply/drift), OIDC GitHub→AWS.  
> **Destaque:** Módulos reutilizáveis, versionados, testados, documentados com ADRs.

### 2. **[gitops-platform](https://github.com/liraa021/gitops-platform)** — Plataforma GitOps Kubernetes
> **ArgoCD App-of-Apps** + **Flux Toolkit** side-by-side — Bootstrap automatizado (Kind/EKS), SealedSecrets/SOPS para secrets, Renovate para dependências, Image Automation/Reflector, Gateway API + Cilium + Cert-Manager + External-DNS, multi-cluster (hub-spoke).  
> **Stack:** Kustomize/Helm, Kubeconform, Kyverno policies, GitHub Actions (test/deploy).  
> **Destaque:** Supply chain security (Cosign verify, SBOM attest), disaster recovery drill documentado.

### 3. **[devsecops-pipeline](https://github.com/liraa021/devsecops-pipeline)** — Pipeline DevSecOps Completa
> **GitHub Actions reusable workflows** — SAST (Semgrep + CodeQL), SAST IaC (Checkov + tfsec), SCA (Trivy + Syft/Grype), Container (Trivy + Cosign sign/verify), DAST (OWASP ZAP), SBOM (SPDX/CycloneDX), Policy-as-Code (OPA/Rego + Kyverno), Dependency Review.  
> **Stack:** Matrix builds, Environments + Approvals, OIDC para clouds, Artifact attestations.  
> **Destaque:** "Shift-left" real — falha no PR, não no deploy; dashboards de métricas de segurança.

### 4. **[observability-stack](https://github.com/liraa021/observability-stack)** — Observabilidade Full-Stack
> **Grafana Stack (Mimir/Loki/Tempo/Pyroscope)** + Prometheus Operator + Alertmanager + OpenTelemetry Collector — SLO/SLI dashboards (latência, erro, throughput, saturação), alertas baseados em SLO (burn rate), trace-to-logs correlation, profiling contínuo.  
> **Stack:** Helm/Kustomize, Grafonnet/Jsonnet, Terraform (managed Grafana Cloud ou self-hosted), GitHub Actions.  
> **Destaque:** Runbooks vinculados a alertas, chaos engineering (Litmus) para validação.

---

## 📜 Certificações & Estudos Contínuos

- **AWS Certified Solutions Architect – Associate** (em andamento)
- **CKA / CKAD / CKS** (roadmap 2025)
- **HashiCorp Terraform Associate** (em andamento)
- **CNCF: GitOps, DevSecOps, Observability** — trilhas oficiais

---

## 📊 GitHub Stats

<div>
  <img height="160em" src="https://github-readme-stats.vercel.app/api?username=liraa021&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true&hide_border=true&custom_title=Cloud%20DevSecOps%20Contributions"/>
  <img height="160em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=liraa021&layout=compact&langs_count=10&theme=tokyonight&hide_border=true&exclude_repo=Liraa021"/>
</div>

---

## 🤝 Conecte-se

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/rodrigo-lira-437a01210)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:rodrigolira94@gmail.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/55SEUNUMERO)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/liraa021)

---

> *"Infrastructure is code. Security is code. Observability is code. Everything is code — versioned, tested, reviewed, deployed."*  
> — **Rodrigo Lira**