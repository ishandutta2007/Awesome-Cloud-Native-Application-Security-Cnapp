# Awesome-Cloud-Native-Application-Security-Cnapp

# Top Cloud-Native Application Security (CNAPP) Tools Ecosystem

<p align="center">
  <a href="https://github.com"><img src="https://shields.io✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
  <img src="https://shields.io" alt="Stars"/>
  <img src="https://shields.io" alt="Forks"/>
  <img src="https://shields.io" alt="Issues"/>
  <img src="https://shields.io" alt="License"/>
  <img src="https://shields.io" alt="PRs Welcome"/>
  <a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>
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

> The global Cloud-Native Application Protection Platform (CNAPP) market exceeds **$17 billion+** in 2026 and is projected to surpass **$48 billion by 2033** (**16.2%+ CAGR**), fueled by cloud security consolidation, eBPF runtime detection, and AI Security Posture Management (AI-SPM). Enterprise cybersecurity leaders (**Palo Alto Networks Prisma Cloud**, **CrowdStrike Falcon Cloud**, **Wiz**, **Datadog**, **Dynatrace**, **Snyk**, **Orca Security**, **Sysdig**, **Aqua Security**, **FortiCNAPP / Lacework**) dominate commercial deployments, while open-source projects (**Trivy**, **Falco**, **Checkov**, **Kyverno**, **Prowler**, **Kubescape**, **Cilium Tetragon**) form the foundational open CNAPP stack.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Cloud-Native Application Protection Platforms (CNAPP) and Cloud Security Suites. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Core CNAPP Modules | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Palo Alto Networks Prisma Cloud (Cortex Cloud)](https://paloaltonetworks.com)** | **~$125B+ Public Market Cap** (NASDAQ: PANW) | 🔶 Comprehensive code-to-cloud CNAPP platform uniting posture management, runtime defense, CIEM, WAAS, and AI-SPM. | CSPM, CWPP, CIEM, ASPM, IaC Scanning, Secrets, CDR, AI-SPM | **Workload/Credit-based** (Starts around **~$12–$20+/workload/month** billed annually; enterprise-quoted) | **No permanent free tier**; **30-day free trial** with guided cloud security posture assessment |
| **[CrowdStrike Falcon Cloud Security](https://crowdstrike.com)** | **~$90B+ Public Market Cap** (NASDAQ: CRWD) | 🦅 Unified CNAPP combining agentless CSPM/CIEM/CDR with Falcon sensor runtime workload protection and Charlotte AI triage. | CSPM, CWPP, CIEM, ASPM, CDR, Container/K8s Security, AI-SPM | **Per-workload / Asset** (Falcon Cloud Security modules starting around **~$10–$22+/asset/month** billed annually) | **No permanent free tier**; **15-day full-platform free trial** with cloud risk assessment |
| **[Datadog Cloud Security (CSM)](https://datadoghq.com)** | **~$40B+ Market Cap** (NASDAQ: DDOG) | 🐕 Real-time Cloud Security Management correlating CSPM misconfigurations, eBPF workload threats, and vulnerability risk with live APM traces. | CSPM, CWPP (eBPF), Vulnerability Management, CIEM, Cloud SIEM, Code Security | **$15/host/month** (CSPM); **$20/host/month** (CSM Enterprise bundle billed annually) | **No permanent free tier**; **14-day full-feature free trial** across AWS, Azure, GCP & K8s |
| **[Wiz](https://wiz.io)** | **$32B Acquisition Scale** (Alphabet / Google acquisition) | 🧙 Agentless-first CNAPP pioneering the Wiz Security Graph to correlate toxic combinations across cloud, containers, code, and AI models. | CSPM, CWPP, CIEM, Vulnerability Management, DSPM, AI-SPM, Wiz Code & Defend | **Quote-based** (Metered by managed cloud workloads/compute resources; annual enterprise contracts) | **No permanent free tier**; custom cloud security graph risk assessment & guided demo |
| **[Dynatrace Application Security](https://dynatrace.com)** | **~$15B–$18B+ Public Market Cap** (NYSE: DT) | 🧠 Runtime Application Protection (RASP) and Kubernetes vulnerability management driven by OneAgent topology and Davis causal AI. | Runtime Vulnerability Analytics, RASP Attack Protection, Kubernetes Security Posture (KSPM) | **Consumption-based (DPS)** (Application Security metered per GiB-hour alongside host monitoring) | **No permanent free tier**; **15-day full-platform free trial** with automatic runtime vulnerability detection |
| **[Snyk (Snyk Cloud & Container)](https://snyk.io)** | **$7.4B Valuation** ($1.1B+ raised, private decacorn) | 💜 Developer-first Application & Cloud Security platform securing custom code (SAST), open-source dependencies (SCA), containers, and IaC. | Snyk Code, Snyk Open Source, Snyk Container, Snyk IaC, AppRisk ASPM | **$25/contributing developer/month** (Team plan; Enterprise custom-quoted with full ASPM & governance) | **Permanent Free Tier**: Free forever for individual developers & small teams (up to **200 tests/mo**) |
| **[Orca Security](https://orca.security)** | **$1.8B Valuation** ($632M+ raised, Series C unicorn) | 🐋 Agentless CNAPP powered by patented **SideScanning™** technology reading workload block storage out-of-band without performance impact. | CSPM, CWPP, CIEM, Vulnerability Management, API Security, DSPM, AI-SPM | **Quote-based** (Metered per cloud compute workload/VM; annual enterprise subscription) | **No permanent free tier**; **14-day free trial** with agentless SideScanning risk report |
