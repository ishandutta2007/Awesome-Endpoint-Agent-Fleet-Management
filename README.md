# Awesome-Endpoint-Agent-Fleet-Management

## Top Endpoint & Agent Fleet Management Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Unified Endpoint Management (UEM), MDM, Telemetry Agent Orchestration, RMM & Zero-Touch Provisioning*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Endpoint & Agent Fleet Management**. These tools centrally deploy, configure, monitor, patch, and govern thousands of distributed servers, laptops, mobile devices, and telemetry agents across hybrid and cloud environments.



**Examples** include Elastic Fleet and Agent Management, Kandji, Jamf Pro, Microsoft Intune, Hexnode, NinjaOne, Atera, Datto RMM, JumpCloud, and VMware Workspace ONE (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, OpenTelemetry agent control planes, cross-platform MDM, RMM fleet orchestration, and live OS query management — ideal for IT administrators, SREs, and security engineers managing large-scale endpoint fleets.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global Unified Endpoint Management (UEM) and Remote Monitoring & Management (RMM) market is valued at approximately $15B–$20B+ and is projected to grow at over 15% CAGR as hybrid work, zero-trust security, and distributed telemetry fleets expand. The sector is **moderately fragmented**: hyperscalers and incumbents (Microsoft Intune, Omnissa, Kaseya/Datto) anchor enterprise suites, while specialized Apple-first MDM vendors (Jamf, Kandji), modern RMM challengers (NinjaOne, Atera), and open-source control planes (FleetDM, OpenTelemetry OpAMP) capture high-growth segments.

## SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Intune](https://microsoft.com)** | Cloud-based Unified Endpoint Management (UEM) service governing Windows, macOS, iOS, Android, and Linux devices with Conditional Access and app lifecycle policies. | $8/user/mo (Intune Plan 1) | 30-day free trial for up to 25 users | ~$245B annual revenue (Microsoft) |
| **[Omnissa Workspace ONE (formerly VMware)](https://omnissa.com)** | Intelligence-driven digital workspace and UEM platform delivering unified access control, application delivery, and multi-OS endpoint lifecycle management. | $3.78/device/mo (Standard) | 30-day free trial via Workspace ONE sandbox | $4.0B valuation |
| **[JumpCloud](https://jumpcloud.com)** | Open directory and cloud device management platform unifying identity, SSO, MFA, and cross-platform MDM policies for Mac, Windows, and Linux endpoints. | $9/user/mo (Device Management) | Free forever for up to 10 users and 10 devices | $2.56B valuation |
| **[NinjaOne](https://ninjaone.com)** | Cloud-native Remote Monitoring and Management (RMM) and endpoint management platform featuring automated OS/third-party patching, remote access, and IT asset tracking. | $3/endpoint/mo (estimated starting tier) | 14-day free trial with full RMM & patching features | $1.9B valuation |
| **[Datto RMM (Kaseya)](https://datto.com)** | Secure cloud-based RMM platform engineered for MSPs and IT teams to monitor, patch, automate, and remotely support distributed endpoint fleets. | $2.50/endpoint/mo (estimated starting tier) | 14-day free trial via guided MSP demo | ~$1.5B ARR (Kaseya) |
| **[Elastic Fleet and Agent Management](https://elastic.co)** | Centralized control plane within the Elastic Stack for deploying, configuring, upgrading, and monitoring Elastic Agents across servers and endpoints at scale. | $95/mo (Elastic Cloud Standard) | 14-day free trial on Elastic Cloud; self-managed Basic tier is free forever (single-node/unlimited agents, core features) | ~$1.3B ARR |
| **[Kandji](https://kandji.io)** | Modern Apple device management (MDM) and endpoint security platform offering zero-touch deployment, automated app patching, and compliance enforcement for macOS, iOS, and iPadOS. | $4/device/mo (minimum 25 devices) | 14-day free trial with full MDM & security features, no CC required | $850M valuation |
| **[Jamf Pro](https://jamf.com)** | Enterprise Apple ecosystem management platform delivering automated device enrollment, self-service app catalogs, OS updates, and endpoint security workflows. | $4/device/mo (Jamf Pro) | 14-day free trial; Jamf Now free forever for up to 3 devices | ~$600M ARR |
| **[Atera](https://atera.com)** | All-in-one AI-powered RMM and PSA platform providing real-time endpoint monitoring, automated patch management, remote troubleshooting, and script execution. | $129/technician/mo (Pro, unlimited endpoints) | 30-day free trial, full Pro features, no CC required | ~$100M+ ARR |
| **[Hexnode UEM](https://hexnode.com)** | Multi-platform Unified Endpoint Management solution supporting kiosk lockdown, remote scripting, geofencing, and compliance tracking across desktop and mobile fleets. | $1/device/mo (Express, min 15 devices) | 14-day free trial with full Enterprise features, no CC required | ~$30M est. rev |



## Open-Source GitHub Projects



- **[Fleet (FleetDM)](https://github.com)**  

  Leading open-source device management (MDM) and osquery fleet orchestration platform for macOS, Windows, Linux, and Chromebooks with GitOps policy workflows.



- **[OpenTelemetry OpAMP (Open Agent Management Protocol)](https://github.com)**  

  CNCF open-source network protocol and reference implementation for remotely configuring, monitoring, and upgrading large fleets of OpenTelemetry Collectors and agents.



- **[Tactical RMM](https://github.com)**  

  Full-featured open-source Remote Monitoring and Management tool built with Django and Vue offering remote shell, patch management, automated scripts, and MeshCentral integration.



- **[MeshCentral](https://github.com)**  

  Lightweight, self-hosted open-source remote computer management web server supporting Intel AMT, remote desktop, terminal access, and file transfers across fleets.



- **[MicroMDM](https://github.com)**  

  High-performance, API-first open-source Mobile Device Management server written in Go for automating Apple macOS and iOS device enrollment and configuration profiles.



- **[NanoMDM](https://github.com)**  

  Minimalist, scalable, cloud-native open-source Apple MDM server designed for microservices architectures and custom device management workflows.



- **[Headwind MDM](https://github.com)**  

  Enterprise-ready open-source Android Mobile Device Management platform supporting kiosk mode, remote app installation, device policies, and GPS tracking.



- **[OpenUEM](https://github.com)**  

  Modern open-source Unified Endpoint Management platform written in Go featuring software deployment, remote VNC/RDP assistance, hardware inventory, and compliance checks.



- **[Wazuh](https://github.com)**  

  Comprehensive open-source XDR and SIEM platform featuring centralized agent fleet configuration, file integrity monitoring, vulnerability detection, and active response.



- **[Osquery](https://github.com)**  

  Foundational open-source endpoint visibility agent exposing macOS, Windows, and Linux systems as high-performance relational SQL tables for fleet-wide querying.



- **[Velociraptor](https://github.com)**  

  Scalable open-source endpoint monitoring, digital forensics, and incident response (DFIR) platform capable of hunting and collecting artifacts across tens of thousands of hosts.



- **[Munki](https://github.com)**  

  Battle-tested open-source macOS software installation and self-service application management suite widely used to manage enterprise Mac fleets.



- **[Rudolph / Santa](https://github.com)**  

  Open-source binary authorization and execution control agent for macOS monitoring and enforcing allow/block lists across enterprise endpoint fleets.



- **[Ansible](https://github.com)**  

  Agentless open-source IT automation and configuration management engine for orchestrating fleet-wide software deployments, patching, and state enforcement.



- **[Salt (SaltStack)](https://github.com)**  

  Event-driven open-source infrastructure automation and remote execution engine using high-speed minion agents to manage thousands of endpoints in parallel.



- **[Puppet](https://github.com)**  

  Mature open-source declarative configuration management tool ensuring continuous state enforcement and drift remediation across server and workstation fleets.



- **[Chef Infra](https://github.com)**  

  Code-driven open-source automation platform transforming endpoint and server infrastructure configurations into testable, version-controlled Ruby recipes.



- **[Bindplane OP (Open Source Collector Management)](https://github.com)**  

  Open-source OpenTelemetry Collector management plane enabling centralized configuration, topology visualization, and fleet rollouts for telemetry agents.



### Additional Strong Open-Source Options



- **[GLPI](https://github.com)** for open-source IT Asset Management (ITAM), automated endpoint inventory agents, and service desk integration.

- **[OCS Inventory NG](https://github.com)** for automated cross-platform hardware/software inventory collection and package deployment across endpoint fleets.

- **[Landscape Client / Canonical Landscape](https://github.com)** for managing, patching, and auditing fleets of Ubuntu Linux desktops and servers.

- **[netboot.xyz](https://github.com)** for open-source PXE network booting and automated bare-metal/workstation OS provisioning.

- Many community **FleetDM GitOps query packs** and **OpenTelemetry OpAMP supervisor implementations** for automated fleet governance.



**Frameworks for building custom systems**: Combine **Fleet (FleetDM) + Osquery** (cross-platform MDM & live queries) with **OpenTelemetry OpAMP** (telemetry agent control), **Tactical RMM / MeshCentral** (remote support & patching), and **Wazuh** (endpoint security & compliance) for a complete open-source endpoint fleet management stack.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Endpoint fleet management and RMM agents operate with root/SYSTEM privileges and remote execution capabilities; always enforce mutual TLS (mTLS), code signing, MFA, and least-privilege RBAC to prevent supply-chain or lateral-movement attacks.

- Pushing untested agent updates, MDM profiles, or automated patches simultaneously across an entire fleet can cause widespread outages; always use staged canary rings and rollback safeguards.



---



**Made for IT administrators, SREs, security engineers, and open-source builders.**  

Let's make endpoint and agent fleet management more open, automated, and secure.
