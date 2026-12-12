<p align="center">
  <img src="assets/banner.svg" alt="Awesome Cloud-Native Application Security (CNAPP) Banner" width="100%" />
</p>

# Awesome-Cloud-Native-Application-Security-Cnapp

## 🛡️ Top Cloud-Native Application Security (CNAPP) Tools Ecosystem

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Native-Application-Security-Cnapp/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Native-Application-Security-Cnapp?style=flat-square" alt="Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Native-Application-Security-Cnapp/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-Native-Application-Security-Cnapp?style=flat-square" alt="Forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Native-Application-Security-Cnapp/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Cloud-Native-Application-Security-Cnapp?style=flat-square" alt="Issues"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Native-Application-Security-Cnapp/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Cloud-Native-Application-Security-Cnapp?style=flat-square" alt="License"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Native-Application-Security-Cnapp/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>



---



# 🚀 Awesome Cloud-Native Application Security (CNAPP)



> 🌟 A curated directory of leading Cloud-Native Application Protection Platforms (CNAPP), CSPM, CWPP, CIEM & AI-SPM suites, and open-source vulnerability scanners (`Trivy`, `Grype`, `Syft`), eBPF runtime security (`Falco`, `Tetragon`, `Tracee`, `KubeArmor`), CSPM/IaC scanners (`Checkov`, `Prowler`, `Kubescape`, `Terrascan`), and Kubernetes policy engines (`Kyverno`, `OPA Gatekeeper`) repositories.



---



## 📌 Overview



Modern **Cloud-Native Application Protection Platforms (CNAPP)** consolidate fragmented cloud and container security tools into a unified, graph-driven security control plane—spanning **code-to-cloud vulnerability scanning**, **Cloud Security Posture Management (CSPM)**, **Cloud Workload Protection (CWPP)**, **Cloud Infrastructure Entitlement Management (CIEM)**, and **AI Security Posture Management (AI-SPM)**.



This repository tracks the modern Cloud-Native Application Security (CNAPP) landscape across two distinct layers:

- ☁️ **SaaS / Hosted Platforms**: Commercial enterprise CNAPP suites combining agentless cloud graph analysis, eBPF runtime protection, and ASPM (e.g., CrowdStrike Falcon Cloud Security, Palo Alto Networks Prisma Cloud, Datadog Cloud Security, Wiz, Dynatrace Application Security, Snyk, Orca Security, FortiCNAPP / Lacework, Sysdig Secure, Aqua Security).

- 🛠️ **Open-Source GitHub Projects**: Container & SBOM vulnerability scanners (`Trivy`, `Grype`, `Syft`, `Clair`, `OSV-Scanner`), eBPF runtime threat detection & enforcement (`Falco`, `Cilium Tetragon`, `Aqua Tracee`, `KubeArmor`), multi-cloud CSPM & IaC scanners (`Checkov`, `Prowler`, `Kubescape`, `Cloud Custodian`, `ScoutSuite`, `Cartography`), and admission policy engines (`Kyverno`, `OPA Gatekeeper`).



---



## 📑 Table of Contents



- [💡 Core CNAPP Pillars & Concepts](#-core-cnapp-pillars--concepts)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 Core CNAPP Pillars & Concepts



| Acronym / Pillar | Full Form / Mechanism | Primary Focus |

|:---|:---|:---|

| **CSPM & CIEM** | Cloud Security Posture Management & Infrastructure Entitlement Management | 🛡️ Continuously auditing cloud misconfigurations, IAM over-permissions, public S3 buckets, and toxic attack paths. |

| **CWPP & eBPF Runtime** | Cloud Workload Protection Platform & Kernel-Level Syscall Telemetry | ⚡ Protecting VMs, containers, Kubernetes pods, and serverless functions against zero-day exploits and container escapes in real time. |

| **ASPM, CDR & AI-SPM** | Application Security Posture, Cloud Detection & Response, & AI Pipelines | 🧠 Correlating code/SBOM vulnerabilities (`CVEs`) with live runtime exposure, cloud audit logs, and LLM/GPU model risks. |



---



## 📊 Sector Overview & Market Dynamics



> The global Cloud-Native Application Protection Platform (CNAPP) market exceeds **$17 billion+** in 2026 and is projected to surpass **$48 billion by 2033** (**16.2%+ CAGR**), fueled by cloud security consolidation, eBPF runtime detection, and AI Security Posture Management (AI-SPM). The commercial market is **moderately concentrated and consolidating** around platform leaders (**Palo Alto Networks Prisma Cloud**, **CrowdStrike Falcon Cloud**, **Wiz**, **Datadog**, **Dynatrace**, **Snyk**, **Orca Security**) rather than winner-take-all, while open-source projects (**Trivy**, **Prowler**, **Grype**, **Kubescape**, **Falco**, **Checkov**, **Kyverno**, **Cilium Tetragon**) form the foundational open CNAPP stack.



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial Cloud-Native Application Protection Platforms (CNAPP) and Cloud Security Suites. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:



| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Core CNAPP Modules | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[Palo Alto Networks Prisma Cloud (Cortex Cloud)](https://paloaltonetworks.com)** | **~$125B+ Public Market Cap** (NASDAQ: PANW) | 🔶 Comprehensive code-to-cloud CNAPP platform uniting posture management, runtime defense, CIEM, WAAS, and AI-SPM. | CSPM, CWPP, CIEM, ASPM, IaC Scanning, Secrets, CDR, AI-SPM | **Workload/Credit-based** (Starts around **~$12–$20+/workload/month** billed annually; enterprise-quoted) | **No permanent free tier**; **30-day free trial** with guided cloud security posture assessment |

| **[CrowdStrike Falcon Cloud Security](https://crowdstrike.com)** | **~$90B+ Public Market Cap** (NASDAQ: CRWD) | 🦅 Unified CNAPP combining agentless CSPM/CIEM/CDR with Falcon sensor runtime workload protection and Charlotte AI triage. | CSPM, CWPP, CIEM, ASPM, CDR, Container/K8s Security, AI-SPM | **Per-workload / Asset** (Falcon Cloud Security modules starting around **~$10–$22+/asset/month** billed annually) | **No permanent free tier**; **15-day full-platform free trial** with cloud risk assessment |

| **[Datadog Cloud Security (CSM)](https://datadoghq.com)** | **~$40B+ Market Cap** (NASDAQ: DDOG) | 🐕 Real-time Cloud Security Management correlating CSPM misconfigurations, eBPF workload threats, and vulnerability risk with live APM traces. | CSPM, CWPP (eBPF), Vulnerability Management, CIEM, Cloud SIEM, Code Security | **$15/host/month** (CSPM); **$20/host/month** (CSM Enterprise bundle billed annually) | **No permanent free tier**; **14-day full-feature free trial** across AWS, Azure, GCP & K8s |

| **[Wiz](https://wiz.io)** | **$32B Acquisition Scale** (Alphabet / Google acquisition) | 🧙 Agentless-first CNAPP pioneering the Wiz Security Graph to correlate toxic combinations across cloud, containers, code, and AI models. | CSPM, CWPP, CIEM, Vulnerability Management, DSPM, AI-SPM, Wiz Code & Defend | **Starts at $24,000/year** for 100 workloads (**$20/workload/month** Wiz Essential; Wiz Advanced **$38,000/year**) | **No permanent free tier**; **14-day guided POC / free trial** with full cloud security graph risk assessment |

| **[Dynatrace Application Security](https://dynatrace.com)** | **~$15B–$18B+ Public Market Cap** (NYSE: DT) | 🧠 Runtime Application Protection (RASP) and Kubernetes vulnerability management driven by OneAgent topology and Davis causal AI. | Runtime Vulnerability Analytics, RASP Attack Protection, Kubernetes Security Posture (KSPM) | **Starts at $0.00225/memory-GiB-hour** (DPS model for Runtime Vulnerability Analytics & RASP) | **No permanent free tier**; **15-day full-platform free trial** with automatic runtime vulnerability detection |

| **[Snyk (Snyk Cloud & Container)](https://snyk.io)** | **$7.4B Valuation** ($1.1B+ raised, private decacorn) | 💜 Developer-first Application & Cloud Security platform securing custom code (SAST), open-source dependencies (SCA), containers, and IaC. | Snyk Code, Snyk Open Source, Snyk Container, Snyk IaC, AppRisk ASPM | **$25/contributing developer/month** (Team plan; Enterprise custom-quoted with full ASPM & governance) | **Permanent Free Tier**: Free forever for individual developers & small teams (up to **200 tests/mo**) |

| **[Orca Security](https://orca.security)** | **$1.8B Valuation** ($632M+ raised, Series C unicorn) | 🐋 Agentless CNAPP powered by patented **SideScanning™** technology reading workload block storage out-of-band without performance impact. | CSPM, CWPP, CIEM, Vulnerability Management, API Security, DSPM, AI-SPM | **Starts at ~$7,000/month** (Small Pack up to ~100 concurrent EC2 workloads on AWS Marketplace) | **No permanent free tier**; **30-day POC / free trial** with agentless SideScanning risk report |

---

## 🛠️ Open-Source GitHub Projects

### Top Open-Source Repositories (Ranked by Stars)

| Repository | GitHub_Stars | Category | Description |
|:---|:---|:---|:---|
| **[aquasecurity/trivy](https://github.com/aquasecurity/trivy)** | [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers) | Container / IaC / SBOM Scanner | All-in-one vulnerability, misconfiguration, secret, and SBOM scanner for containers, Kubernetes, and IaC. |
| **[prowler-cloud/prowler](https://github.com/prowler-cloud/prowler)** | [![GitHub_Stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers) | Multi-Cloud CSPM | Open-source cloud security posture assessment, auditing, and compliance tool for AWS, Azure, GCP, and Kubernetes. |
| **[anchore/grype](https://github.com/anchore/grype)** | [![GitHub_Stars](https://img.shields.io/github/stars/anchore/grype?style=social&color=white)](https://github.com/anchore/grype/stargazers) | Vulnerability Scanner | Fast vulnerability scanner for container images, filesystems, and SBOMs. |
| **[kubescape/kubescape](https://github.com/kubescape/kubescape)** | [![GitHub_Stars](https://img.shields.io/github/stars/kubescape/kubescape?style=social&color=white)](https://github.com/kubescape/kubescape/stargazers) | Kubernetes Security (KSPM) | CNCF Kubernetes security platform providing risk analysis, RBAC visualizer, and image vulnerability scanning. |
| **[google/osv-scanner](https://github.com/google/osv-scanner)** | [![GitHub_Stars](https://img.shields.io/github/stars/google/osv-scanner?style=social&color=white)](https://github.com/google/osv-scanner/stargazers) | Vulnerability Scanner | Official vulnerability scanner for OSV.dev matching dependencies against open-source vulnerability advisories. |
| **[quay/clair](https://github.com/quay/clair)** | [![GitHub_Stars](https://img.shields.io/github/stars/quay/clair?style=social&color=white)](https://github.com/quay/clair/stargazers) | Container Vulnerability Analysis | Open-source static analysis engine for vulnerabilities in application and OCI container images. |
| **[anchore/syft](https://github.com/anchore/syft)** | [![GitHub_Stars](https://img.shields.io/github/stars/anchore/syft?style=social&color=white)](https://github.com/anchore/syft/stargazers) | SBOM Generator | CLI tool and Go library for generating Software Bills of Materials (SBOM) from container images and filesystems. |
| **[falcosecurity/falco](https://github.com/falcosecurity/falco)** | [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers) | eBPF Runtime Security (CWPP) | CNCF graduated cloud-native runtime security tool detecting anomalous activity via kernel syscalls and eBPF. |
| **[bridgecrewio/checkov](https://github.com/bridgecrewio/checkov)** | [![GitHub_Stars](https://img.shields.io/github/stars/bridgecrewio/checkov?style=social&color=white)](https://github.com/bridgecrewio/checkov/stargazers) | IaC Security Scanner | Static code analysis for Terraform, CloudFormation, Kubernetes, Helm, and Dockerfiles. |
| **[kyverno/kyverno](https://github.com/kyverno/kyverno)** | [![GitHub_Stars](https://img.shields.io/github/stars/kyverno/kyverno?style=social&color=white)](https://github.com/kyverno/kyverno/stargazers) | Kubernetes Policy Engine | Kubernetes-native policy engine to validate, mutate, generate, and verify configurations. |
| **[nccgroup/ScoutSuite](https://github.com/nccgroup/ScoutSuite)** | [![GitHub_Stars](https://img.shields.io/github/stars/nccgroup/ScoutSuite?style=social&color=white)](https://github.com/nccgroup/ScoutSuite/stargazers) | Multi-Cloud CSPM | Multi-cloud security auditing tool assessing cloud posture across AWS, Azure, GCP, Alibaba, and Oracle Cloud. |
| **[cloud-custodian/cloud-custodian](https://github.com/cloud-custodian/cloud-custodian)** | [![GitHub_Stars](https://img.shields.io/github/stars/cloud-custodian/cloud-custodian?style=social&color=white)](https://github.com/cloud-custodian/cloud-custodian/stargazers) | Cloud Governance & CSPM | CNCF rules engine for cloud security, cost optimization, and real-time compliance enforcement. |
| **[cilium/tetragon](https://github.com/cilium/tetragon)** | [![GitHub_Stars](https://img.shields.io/github/stars/cilium/tetragon?style=social&color=white)](https://github.com/cilium/tetragon/stargazers) | eBPF Runtime Security & Enforcement | eBPF-based security observability and real-time runtime enforcement for Kubernetes and Linux. |
| **[tenable/terrascan](https://github.com/tenable/terrascan)** | [![GitHub_Stars](https://img.shields.io/github/stars/tenable/terrascan?style=social&color=white)](https://github.com/tenable/terrascan/stargazers) | IaC Security Scanner | Static code analyzer for Infrastructure as Code to detect compliance and security violations. |
| **[aquasecurity/tracee](https://github.com/aquasecurity/tracee)** | [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/tracee?style=social&color=white)](https://github.com/aquasecurity/tracee/stargazers) | eBPF Runtime Security | Linux runtime security and forensics tool using eBPF to trace system calls and behavioral events. |
| **[open-policy-agent/gatekeeper](https://github.com/open-policy-agent/gatekeeper)** | [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/gatekeeper?style=social&color=white)](https://github.com/open-policy-agent/gatekeeper/stargazers) | Kubernetes Policy Engine | Policy controller for Kubernetes powered by Open Policy Agent (OPA) and Rego. |
| **[cartography-cncf/cartography](https://github.com/cartography-cncf/cartography)** | [![GitHub_Stars](https://img.shields.io/github/stars/cartography-cncf/cartography?style=social&color=white)](https://github.com/cartography-cncf/cartography/stargazers) | Cloud Asset & Attack Graph | CNCF Python tool that consolidates infrastructure assets and their relationships in a Neo4j graph. |
| **[kubearmor/KubeArmor](https://github.com/kubearmor/KubeArmor)** | [![GitHub_Stars](https://img.shields.io/github/stars/kubearmor/KubeArmor?style=social&color=white)](https://github.com/kubearmor/KubeArmor/stargazers) | eBPF Runtime Enforcement | Cloud-native runtime security enforcement system using LSMs and eBPF to restrict pod/container behavior. |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Native-Application-Security-Cnapp&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Native-Application-Security-Cnapp&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Cloud-Native Application Security (CNAPP)**! 🙏

If you find this curated directory helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute your favorite cloud-native security tools
- 📢 **Share** it with your DevSecOps, Cloud Security, and Kubernetes communities
- ☕ **Buy me a coffee / Sponsor** on [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

---

## 🤝 How to Contribute

Contributions are welcome! Feel free to open an issue or submit a Pull Request to add new CNAPP platforms, open-source security tools, or updated pricing/feature details.

---

## ⚖️ Disclaimer

All product names, logos, and brands are property of their respective owners. Pricing and valuation figures are based on publicly available information and are subject to change.
