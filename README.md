<!--
  github.com/abdulzaferdevops/abdulzaferdevops
  Alternative taglines (swap into the italic line under the banner):
  1. OCI architecture for regulated workloads: hub-and-spoke networks, hybrid identity, cross-region DR.
  2. I design and run Oracle Cloud Infrastructure for banking-grade workloads: segmented, recoverable, observable.
  3. 15+ years of infrastructure, now building OCI landing zones for regulated, hybrid enterprise estates.
-->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:C74634&height=190&section=header&text=Abdul%20Zafer&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Senior%20Oracle%20Cloud%20Infrastructure%20Engineer&descSize=18&descAlignY=58" alt="Abdul Zafer, Senior Oracle Cloud Infrastructure Engineer" width="100%" />
</p>

<p align="center"><b>OCI Architect · Multi-Cloud &amp; Hybrid Infrastructure · Muscat, Oman</b></p>

<p align="center"><i>OCI architecture for regulated workloads: hub-and-spoke networks, hybrid identity, cross-region DR.</i></p>

<p align="center">
  <a href="https://www.linkedin.com/in/abdulzafer2004"><img src="https://img.shields.io/badge/LinkedIn-abdulzafer2004-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="mailto:abdulzafer.devops@gmail.com"><img src="https://img.shields.io/badge/Email-Get_in_touch-C74634?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

## About

I'm a Senior OCI Engineer at **Rihal**, designing and maintaining Oracle Cloud Infrastructure hub-and-spoke network architectures for enterprise customers. I have 15+ years across infrastructure, virtualisation and cloud, from running VMware and Hyper-V estates to hands-on OCI delivery for regulated banking workloads. The problems I solve: landing workloads in OCI without breaking hybrid connectivity or identity, keeping network blast radius small, and building cross-region DR that is tested rather than assumed. Most of my work sits in hybrid estates spanning on-premises, OCI and Azure.

## Currently

- **Day job:** OCI hub-and-spoke network architectures for enterprise customers at Rihal.
- **Building to learn:** Docker on OCI (supply-chain security, Vault secrets, Container Instances) · Kubernetes on OKE (Workload Identity, GitOps, autoscaling) · a reusable Terraform module library for OCI. See [Docker Labs](#docker-labs), [Kubernetes Labs](#kubernetes-labs) and [OCI Labs](#oci-labs).
- **Open to:** Staff / Principal OCI Engineer · Platform Engineering · Cloud Architect roles. Based in Muscat; open to GCC, remote or relocation.
- **Latest certification:** OCI 2026 Certified Architect Associate (10/2026).

## Skills

<!-- OCI services have patchy logo coverage in badge sets, so OCI-specific services are plain text. Badges are kept for tools with reliable logos. -->

| Area | Stack |
|:--|:--|
| **Cloud & OCI** | ![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-C74634?style=for-the-badge) ![OKE](https://img.shields.io/badge/OKE-C74634?style=for-the-badge&logo=kubernetes&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge) ![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge)<br>![Oracle Linux](https://img.shields.io/badge/Oracle_Linux-C74634?style=for-the-badge) ![RHEL](https://img.shields.io/badge/RHEL-EE0000?style=for-the-badge&logo=redhat&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white) ![Windows Server](https://img.shields.io/badge/Windows_Server-0078D4?style=for-the-badge)<br>Landing zones · Compartments · OCI Functions · API Gateway · Container Registry · Container Instances · Instance configurations & autoscaling |
| **Networking & Connectivity** | Hub-and-spoke · VCN · Subnets · Route tables · NSGs · Security lists · OCI Network Firewall<br>DRG transit routing · LPG / RPC peering · Site-to-Site IPSec VPN · FastConnect · BGP · Load Balancers · WAF · Hybrid DNS (private views, resolvers) |
| **Security & Governance** | OCI IAM / IDCS Identity Domains · Policies · Dynamic groups · Federation & SSO with Azure AD and on-premises AD · SAML / OAuth2 · MFA · RBAC<br>Cloud Guard · Security Zones · Vault · Certificates · Vulnerability Scanning · CIS hardening |
| **Migration & DR** | ![VMware vSphere](https://img.shields.io/badge/VMware_vSphere-607078?style=for-the-badge) ![Hyper-V](https://img.shields.io/badge/Hyper--V-0078D4?style=for-the-badge)<br>On-premises → OCI lift-and-shift · Native OCI backup · Cross-region DR · Full Stack Disaster Recovery |
| **Observability** | Monitoring · Alarms · Notifications · Logging · Logging Analytics · Service Connector Hub · APM |
| **IaC & Automation** | ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white) ![OCI Resource Manager](https://img.shields.io/badge/OCI_Resource_Manager-C74634?style=for-the-badge) ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)<br>![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Podman](https://img.shields.io/badge/Podman-892CA0?style=for-the-badge&logo=podman&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)<br>CI/CD · Docker Compose · Trivy · Cosign · SBOM |

## Selected work

<!-- Employer name removed: "a GCC bank" is used throughout.
     Muscat + "bank" + exact dates + LinkedIn may still identify the employer; drop the dates if that matters.
     Add outcome numbers (downtime, RTO/RPO, mailbox counts) here when you can publish them. -->

**1 · On-premises to OCI migration** · 04/2023 → 12/2023
- **Problem:** A GCC bank needed 50+ critical servers and applications moved from on-premises into OCI.
- **What I did:** Core infrastructure team member on the migration.
- **Outcome:** 50+ critical servers and applications running on OCI.

**2 · Core banking compute platform on OCI** · 06/2024 → 04/2025
<!-- Your brief named Temenos T24. Restore "Temenos T24 core banking" only if cleared; it helps search. -->
- **Problem:** A regulated core banking platform needed OCI compute and networking built for high availability and security compliance.
- **What I did:** Built Windows, Oracle Linux and Ubuntu servers; designed secure VCNs, subnets and routing with segmentation and firewall rules.
- **Outcome:** A segmented, firewalled OCI foundation for the core banking workload.

**3 · Virtualisation estate, 100+ VMs** · VMware vSphere and Hyper-V
- **Problem:** A hybrid VMware / Azure / OCI estate needed its on-premises virtualisation layer to stay resilient, secure and performant.
- **What I did:** Designed, implemented and ran vSphere and Hyper-V estates of 100+ VMs.
- **Outcome:** The on-premises platform that hybrid and OCI workloads were built alongside.

<details>
<summary><b>Earlier: hybrid identity and messaging (Microsoft 365, Exchange)</b></summary>

**4 · Hybrid Microsoft 365 E5 deployment** · 01/2024 → 04/2024
- **Problem:** On-premises AD and Microsoft 365 needed one identity and security model.
- **What I did:** Integrated on-premises AD with Azure AD; configured federation, Conditional Access, Intune, Defender, SSO and DLP.
- **Outcome:** Hybrid identity with SSO and Conditional Access across on-premises and cloud.

**5 · Exchange on-premises to Exchange Online migration (led)** · 01/2020 → 04/2021
- **Problem:** On-premises Exchange had to move to Exchange Online without losing mail flow or sender reputation.
- **What I did:** Led the migration: Azure AD Connect, staged and batch moves, mail-flow cutover, SPF/DKIM/DMARC.
- **Outcome:** Mailboxes on Exchange Online with authenticated mail flow (SPF/DKIM/DMARC).

</details>

## CI/CD Labs

GitHub → Jenkins → Docker → Oracle Linux app server on OCI. Each lab is a working pipeline with tests, rollback and a write-up.

| Lab | What it demonstrates | Status |
|:--|:--|:--|
| [`jenkins-static-site-deploy`](https://github.com/abdulzaferdevops/jenkins-static-site-deploy) | Webhook-triggered deploys, atomic release switch, live verification, one-click rollback, least-privilege deploy user | ✅ Done |
| [`jenkins-flask-api-pipeline`](https://github.com/abdulzaferdevops/jenkins-flask-api-pipeline) | Lint and test gates, systemd service, health check with automatic rollback | ✅ Done |
| [`jenkins-java-app-pipeline`](https://github.com/abdulzaferdevops/jenkins-java-app-pipeline) | Maven in Docker build agents, JUnit and JaCoCo coverage gate, checksum-verified JAR artefacts, release-aware health check with automatic rollback | ✅ Done |
| [`docker-build-push-ocir`](https://github.com/abdulzaferdevops/docker-build-push-ocir) | Multi-stage non-root image, tests inside the build, Trivy gate (fixed 4 HIGH, −36 MB), pushed to OCI Container Registry by digest | ✅ Done |
| [`app-server-podman-deploy`](https://github.com/abdulzaferdevops/app-server-podman-deploy) | Rootless Podman + Quadlet, deploy by digest with no sudo, chained from Lab 4 for one-push CD, automatic and on-demand rollback | ✅ Done |
| [`jenkins-shared-library`](https://github.com/abdulzaferdevops/jenkins-shared-library) | Versioned `@Library` (tag-pinned), tested shell helpers, injection-safe SSH, docs-only deploy skip; first consumer Lab 1 | ✅ Done |
| [`blue-green-nginx-deploy`](https://github.com/abdulzaferdevops/blue-green-nginx-deploy) | Blue-green behind nginx: preview-tested idle slot, zero failed requests across 630 during the switch, 1.2 s rollback, least-privilege switch via a 2-command sudo rule | ✅ Done |
| [`jenkins-pr-checks-security-gates`](https://github.com/abdulzaferdevops/jenkins-pr-checks-security-gates) | 5 parallel PR gates (tests, gitleaks, bandit, Trivy, hadolint) reported as required GitHub status checks; protected `main`; gates run on a copy, never with Jenkins' secrets | ✅ Done |
| [`jenkins-config-as-code`](https://github.com/abdulzaferdevops/jenkins-config-as-code) | Jenkins as code (pinned image, 102 pinned plugins, CasC + Job DSL, CI boot test); daily AES-256 backups to OCI Object Storage via write-only link with 7-day retention; restore drill: 19 s to a working controller | ✅ Done |
| `cicd-observability-oci` | OCI Logging, Monitoring and Alarms for deploys (needs a personal tenancy; not built) | Planned |
| "The OCI lab environment was decommissioned after the series; each repo's README records the measured results." | | |

## Docker Labs

Docker Engine on Oracle Linux in OCI, from single images to production patterns: supply-chain security, secrets, networking and OCI-native runtimes. Builds on CI/CD Labs 4 and 5; each lab ships a Compose or Terraform setup, measured results and a teardown script.

<!-- Turn each repo name into a link only once it is public. Status: ✅ Done · 🚧 In progress · Planned -->

| Lab | What it demonstrates | Status |
|:--|:--|:--|
| `docker-compose-multi-service` | App + Postgres + nginx with health-gated startup, named volumes, isolated networks, `.env` handling, backup and restore of the data volume | Planned |
| `docker-image-hardening` | Slim vs Alpine vs distroless compared on size and CVE count; non-root, read-only root filesystem, dropped capabilities, `no-new-privileges` | Planned |
| `docker-supply-chain-security` | SBOM with Syft, Grype scan gate, Cosign-signed images in OCI Container Registry, signature verified before every deploy | Planned |
| `docker-multi-arch-builds` | Buildx images for amd64 and arm64 (OCI Ampere A1), build cache, one multi-arch manifest in OCIR | Planned |
| `docker-networking-deep-dive` | Bridge, host and user-defined networks, container DNS, nginx reverse proxy with TLS, NSG rules for the host | Planned |
| `docker-secrets-oci-vault` | Runtime secrets from OCI Vault via instance principals: no credentials in images, env files or Git | Planned |
| `oci-container-instances-deploy` | Same image on Compute + Load Balancer vs OCI Container Instances, provisioned with Terraform, with a cost and ops comparison | Planned |
| `docker-observability-oci` | Container logs to OCI Logging, cAdvisor + Prometheus + Grafana metrics, OCI Alarms on unhealthy containers | Planned |

## Kubernetes Labs

Kubernetes on OCI Kubernetes Engine (OKE), from a private Terraform-built cluster to day-2 operations: identity, ingress, GitOps, autoscaling, backup and upgrades. Builds on the Docker Labs images in OCIR; each lab ships Terraform and manifests or Helm charts, measured results and a teardown script.

<!-- Turn each repo name into a link only once it is public. Status: ✅ Done · 🚧 In progress · Planned -->

| Lab | What it demonstrates | Status |
|:--|:--|:--|
| `oke-cluster-terraform` | Private OKE cluster with Terraform: private API endpoint, VCN-native pod networking, managed node pools spread across fault domains, Bastion access, NSGs per tier | Planned |
| `oke-workload-identity-vault` | OKE Workload Identity so pods call OCI APIs without keys; secrets from OCI Vault through the Secrets Store CSI driver | Planned |
| `oke-ingress-tls` | OCI Native Ingress Controller on an OCI Load Balancer, cert-manager TLS, WAF in front, NSG-scoped exposure | Planned |
| `oke-gitops-argocd` | Argo CD GitOps from Git to cluster, images pulled from OCIR by digest, Kyverno admission that only runs Cosign-signed images | Planned |
| `oke-network-policies` | Default-deny NetworkPolicies, namespace isolation, tested allow-lists between app, API and database tiers | Planned |
| `oke-autoscaling-patterns` | HPA, Cluster Autoscaler on node pools, and virtual nodes compared under load, with cost notes | Planned |
| `oke-storage-backup` | Block Volume and File Storage CSI, Velero backups to OCI Object Storage, timed restore drill | Planned |
| `oke-observability` | Container logs to OCI Logging, Prometheus + Grafana metrics, OCI Alarms and Notifications on failing workloads | Planned |
| `oke-zero-downtime-upgrades` | Kubernetes version upgrade with node pool cycling, PodDisruptionBudgets and readiness probes; failed requests measured during the upgrade | Planned |

## OCI Labs

Reference builds of the patterns I use at work, rebuilt from scratch with no client data. Each repo ships Terraform, an architecture diagram and a teardown script.

<!-- Turn each repo name into a link only once it is public; dead links on a profile read badly. Update Status as you go. -->

| Repo | What it demonstrates | Status |
|:--|:--|:--|
| `oci-landing-zone` | Compartments, IAM policies, dynamic groups and defined tags as a Terraform baseline | Planned |
| `oci-hub-spoke-network` | DRG transit routing, hub VCN with OCI Network Firewall, spoke VCNs, route tables, NSGs | Planned |
| `oci-hybrid-connectivity` | Site-to-Site IPSec VPN with BGP to a simulated on-premises edge, plus hybrid DNS | Planned |
| `oci-terraform-modules` | Versioned, reusable modules: VCN, subnets, NSGs, compute, load balancers | Planned |
| `oci-identity-federation` | Identity Domains federated with Azure AD: SAML SSO, MFA, group-to-policy mapping | Planned |
| `oci-security-baseline` | CIS hardening with Cloud Guard, Security Zones, Vault, Certificates, Vulnerability Scanning | Planned |
| `oci-observability` | Monitoring, Alarms, Notifications, Logging, Logging Analytics, Service Connector Hub, APM end to end | Planned |
| `oci-cross-region-dr` | Full Stack Disaster Recovery plans, cross-region backup, failover and switchback runbook | Planned |
| `oci-devops-pipelines` | OCI DevOps build and deploy pipelines to OKE, OCI Functions and API Gateway | Planned |

## Certifications

<p>
  <a href="https://catalog-education.oracle.com/ords/certview/sharebadge?id=EB1550AC5B4E24CEDDC56C52F631ACB007992210F54337FAA56641749604D604"><img src="https://img.shields.io/badge/OCI_2026_Certified_Architect_Associate-C74634?style=for-the-badge" alt="OCI 2026 Certified Architect Associate" /></a>
  <a href="https://catalog-education.oracle.com/pls/certview/sharebadge?id=C581B653AA56968CC77019C84BB3275A57B51A6346DECD73D564CA14D5471690"><img src="https://img.shields.io/badge/OCI_2026_Certified_Observability_Professional-C74634?style=for-the-badge" alt="OCI 2026 Certified Observability Professional" /></a>
  <img src="https://img.shields.io/badge/OCI_Kubernetes_Engine_Specialist-C74634?style=for-the-badge" alt="OCI Kubernetes Engine Specialist" />
</p>

Plus OCI Multicloud Architect Associate, AZ-400 DevOps Engineer Expert, Azure Administrator Associate, PMP, ITIL 4 and CCNA. Oracle badges link to verified Oracle certification pages.

<details>
<summary><b>All 15 certifications</b></summary>

| Oracle | Microsoft | Other |
|:--|:--|:--|
| [OCI 2026 Certified Architect Associate](https://catalog-education.oracle.com/ords/certview/sharebadge?id=EB1550AC5B4E24CEDDC56C52F631ACB007992210F54337FAA56641749604D604) · 10/2026 | DevOps Engineer Expert AZ-400 · 10/2025 | PMP · 02/2025 |
| [OCI 2026 Certified Observability Professional](https://catalog-education.oracle.com/pls/certview/sharebadge?id=C581B653AA56968CC77019C84BB3275A57B51A6346DECD73D564CA14D5471690) · 10/2026 | Azure Administrator Associate · 10/2025 | ITIL 4 Foundation · 11/2023 |
| OCI Kubernetes Engine Specialist · 04/2026 | Microsoft 365 Certified Administrator Expert · 10/2021 | CCNA · 03/2013 |
| OCI 2025 Certified Architect Associate · 12/2025 | MCSE Productivity and Cloud Platform & Infrastructure · 2016 | |
| [OCI 2025 Certified Foundations Associate](https://catalog-education.oracle.com/pls/certview/sharebadge?id=F1DE8A815865F19D233A168F4B276B127C95004A48BEB7971CB92887067BCCF6) · 12/2025 | MCSA · 2016 | |
| OCI Multicloud Architect Associate · 11/2025 | MCITP · 2013 | |

</details>

<!-- Enable once 5+ lab repos are public; until then this card shows very little.
## Languages
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=abdulzaferdevops&layout=compact&langs_count=6&theme=transparent&hide_border=true" alt="Top languages" />
</p>
-->

## How I work

- **Plan before apply.** Idempotent Terraform; every change goes through a reviewed `plan` before it touches a tenancy.
- **Blast radius first.** Compartments, NSGs and route tables are drawn so a mistake in one spoke stays in that spoke.
- **Cost is a design input.** Defined tags and cost-tracking go in on day one, not after the first invoice.
- **Docs are part of delivery.** Diagrams, runbooks and DR test notes ship with the change, or it isn't done.

## Connect

[LinkedIn](https://www.linkedin.com/in/abdulzafer2004) · [Email](mailto:abdulzafer.devops@gmail.com)

**Verified Oracle certifications:** [OCI 2026 Certified Architect Associate](https://catalog-education.oracle.com/ords/certview/sharebadge?id=EB1550AC5B4E24CEDDC56C52F631ACB007992210F54337FAA56641749604D604) · [OCI 2026 Certified Observability Professional](https://catalog-education.oracle.com/pls/certview/sharebadge?id=C581B653AA56968CC77019C84BB3275A57B51A6346DECD73D564CA14D5471690) · [OCI 2025 Certified Foundations Associate](https://catalog-education.oracle.com/pls/certview/sharebadge?id=F1DE8A815865F19D233A168F4B276B127C95004A48BEB7971CB92887067BCCF6)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:C74634,100:0d1117&height=100&section=footer" width="100%" alt="" />
