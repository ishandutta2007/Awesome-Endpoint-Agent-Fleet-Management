<p align="center">
  <img src="assets/banner.svg" alt="Awesome Endpoint &amp; Agent Fleet Management Banner" width="100%"/>
</p>

# Awesome Endpoint & Agent Fleet Management

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## Top Unified Endpoint Management (UEM), MDM, RMM & Telemetry Agent Ecosystem

**Curated List of SaaS Platforms & Open-Source GitHub Projects**  
*Focused on Unified Endpoint Management (UEM), Mobile Device Management (MDM), Remote Monitoring & Management (RMM), OpenTelemetry OpAMP, and Zero-Touch Provisioning*  
**Last updated: January 2027**

This repository is a comprehensive, curated directory of **enterprise SaaS platforms** and **self-hosted open-source projects** for **Endpoint & Agent Fleet Management**. Whether you are managing thousands of macOS, Windows, Linux, iOS, or Android devices, or orchestrating distributed observability collectors and security agents, these tools deliver centralized configuration, automated OS/application patching, live OS querying, and zero-trust compliance across hybrid and cloud environments.



**Examples** include Elastic Fleet and Agent Management, Kandji, Jamf Pro, Microsoft Intune, Hexnode, NinjaOne, Atera, Datto RMM, JumpCloud, and VMware Workspace ONE (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, OpenTelemetry agent control planes, cross-platform MDM, RMM fleet orchestration, and live OS query management — ideal for IT administrators, SREs, and security engineers managing large-scale endpoint fleets.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global Unified Endpoint Management (UEM) and Remote Monitoring & Management (RMM) market is valued at approximately $15B–$20B+ and is projected to grow at over 15% CAGR as hybrid work, zero-trust security, and distributed telemetry fleets expand. The sector is **moderately fragmented**: hyperscalers and incumbents (Microsoft Intune, Omnissa, Kaseya/Datto) anchor enterprise suites, while specialized Apple-first MDM vendors (Jamf, Kandji), modern RMM challengers (NinjaOne, Atera), and open-source control planes (FleetDM, OpenTelemetry OpAMP) capture high-growth segments.

## ☁️ SaaS/Hosted Platforms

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



## 🛠️ Open-Source GitHub Projects

- **[Ansible](https://github.com/ansible/ansible)** [![GitHub stars](https://img.shields.io/github/stars/ansible/ansible?style=social&color=white)](https://github.com/ansible/ansible/stargazers)  
  Agentless open-source IT automation and configuration management engine for orchestrating fleet-wide software deployments, patching, and state enforcement.

- **[Osquery](https://github.com/osquery/osquery)** [![GitHub stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  Foundational open-source endpoint visibility agent exposing macOS, Windows, and Linux systems as high-performance relational SQL tables for fleet-wide querying.

- **[Vector](https://github.com/vectordotdev/vector)** [![GitHub stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  High-performance, Rust-based observability data pipeline and endpoint telemetry agent for collecting, transforming, and routing logs and metrics across fleets.

- **[Salt (SaltStack)](https://github.com/saltstack/salt)** [![GitHub stars](https://img.shields.io/github/stars/saltstack/salt?style=social&color=white)](https://github.com/saltstack/salt/stargazers)  
  Event-driven open-source infrastructure automation and remote execution engine using high-speed minion agents to manage thousands of endpoints in parallel.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Comprehensive open-source XDR and SIEM platform featuring centralized agent fleet configuration, file integrity monitoring, vulnerability detection, and active response.

- **[netboot.xyz](https://github.com/netbootxyz/netboot.xyz)** [![GitHub stars](https://img.shields.io/github/stars/netbootxyz/netboot.xyz?style=social&color=white)](https://github.com/netbootxyz/netboot.xyz/stargazers)  
  Open-source PXE network booting and automated bare-metal/workstation OS provisioning platform for rapid endpoint fleet imaging.

- **[Puppet](https://github.com/puppetlabs/puppet)** [![GitHub stars](https://img.shields.io/github/stars/puppetlabs/puppet?style=social&color=white)](https://github.com/puppetlabs/puppet/stargazers)  
  Mature open-source declarative configuration management tool ensuring continuous state enforcement and drift remediation across server and workstation fleets.

- **[Chef Infra](https://github.com/chef/chef)** [![GitHub stars](https://img.shields.io/github/stars/chef/chef?style=social&color=white)](https://github.com/chef/chef/stargazers)  
  Code-driven open-source automation platform transforming endpoint and server infrastructure configurations into testable, version-controlled Ruby recipes.

- **[MeshCentral](https://github.com/Ylianst/MeshCentral)** [![GitHub stars](https://img.shields.io/github/stars/Ylianst/MeshCentral?style=social&color=white)](https://github.com/Ylianst/MeshCentral/stargazers)  
  Lightweight, self-hosted open-source remote computer management web server supporting Intel AMT, remote desktop, terminal access, and file transfers across fleets.

- **[GLPI](https://github.com/glpi-project/glpi)** [![GitHub stars](https://img.shields.io/github/stars/glpi-project/glpi?style=social&color=white)](https://github.com/glpi-project/glpi/stargazers)  
  Open-source IT Asset Management (ITAM) platform with automated endpoint inventory agents, software tracking, and service desk integration.

- **[Fleet (FleetDM)](https://github.com/fleetdm/fleet)** [![GitHub stars](https://img.shields.io/github/stars/fleetdm/fleet?style=social&color=white)](https://github.com/fleetdm/fleet/stargazers)  
  Leading open-source device management (MDM) and osquery fleet orchestration platform for macOS, Windows, Linux, and Chromebooks with GitOps policy workflows.

- **[Velociraptor](https://github.com/Velocidex/velociraptor)** [![GitHub stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers)  
  Scalable open-source endpoint monitoring, digital forensics, and incident response (DFIR) platform capable of hunting and collecting artifacts across tens of thousands of hosts.

- **[Santa](https://github.com/google/santa)** [![GitHub stars](https://img.shields.io/github/stars/google/santa?style=social&color=white)](https://github.com/google/santa/stargazers)  
  Open-source binary authorization and execution control agent for macOS monitoring and enforcing allow/block lists across enterprise endpoint fleets.

- **[Tactical RMM](https://github.com/amidaware/tacticalrmm)** [![GitHub stars](https://img.shields.io/github/stars/amidaware/tacticalrmm?style=social&color=white)](https://github.com/amidaware/tacticalrmm/stargazers)  
  Full-featured open-source Remote Monitoring and Management tool built with Django and Vue offering remote shell, patch management, automated scripts, and MeshCentral integration.

- **[Munki](https://github.com/munki/munki)** [![GitHub stars](https://img.shields.io/github/stars/munki/munki?style=social&color=white)](https://github.com/munki/munki/stargazers)  
  Battle-tested open-source macOS software installation and self-service application management suite widely used to manage enterprise Mac fleets.

- **[Grafana Alloy](https://github.com/grafana/alloy)** [![GitHub stars](https://img.shields.io/github/stars/grafana/alloy?style=social&color=white)](https://github.com/grafana/alloy/stargazers)  
  Open-source OpenTelemetry Collector distribution with built-in Prometheus pipelines and fleet-wide remote configuration support.

- **[MicroMDM](https://github.com/micromdm/micromdm)** [![GitHub stars](https://img.shields.io/github/stars/micromdm/micromdm?style=social&color=white)](https://github.com/micromdm/micromdm/stargazers)  
  High-performance, API-first open-source Mobile Device Management server written in Go for automating Apple macOS and iOS device enrollment and configuration profiles.

- **[Headwind MDM](https://github.com/hmdm-io/hmdm-server)** [![GitHub stars](https://img.shields.io/github/stars/hmdm-io/hmdm-server?style=social&color=white)](https://github.com/hmdm-io/hmdm-server/stargazers)  
  Enterprise-ready open-source Android Mobile Device Management platform supporting kiosk mode, remote app installation, device policies, and GPS tracking.

- **[NanoMDM](https://github.com/micromdm/nanomdm)** [![GitHub stars](https://img.shields.io/github/stars/micromdm/nanomdm?style=social&color=white)](https://github.com/micromdm/nanomdm/stargazers)  
  Minimalist, scalable, cloud-native open-source Apple MDM server designed for microservices architectures and custom device management workflows.

- **[OpenTelemetry OpAMP (opamp-go)](https://github.com/open-telemetry/opamp-go)** [![GitHub stars](https://img.shields.io/github/stars/open-telemetry/opamp-go?style=social&color=white)](https://github.com/open-telemetry/opamp-go/stargazers)  
  CNCF open-source network protocol and Go reference implementation for remotely configuring, monitoring, and upgrading large fleets of OpenTelemetry Collectors and agents.

- **[OpenUEM](https://github.com/openuem/openuem-server)** [![GitHub stars](https://img.shields.io/github/stars/openuem/openuem-server?style=social&color=white)](https://github.com/openuem/openuem-server/stargazers)  
  Modern open-source Unified Endpoint Management platform written in Go featuring software deployment, remote VNC/RDP assistance, hardware inventory, and compliance checks.

- **[Bindplane OP](https://github.com/observIQ/bindplane-op)** [![GitHub stars](https://img.shields.io/github/stars/observIQ/bindplane-op?style=social&color=white)](https://github.com/observIQ/bindplane-op/stargazers)  
  Open-source OpenTelemetry Collector management plane enabling centralized configuration, topology visualization, and fleet rollouts for telemetry agents.

### 🧩 Additional Strong Open-Source Options

- **[OCS Inventory NG](https://github.com/OCSInventory-NG/OCSInventory-Server)** [![GitHub stars](https://img.shields.io/github/stars/OCSInventory-NG/OCSInventory-Server?style=social&color=white)](https://github.com/OCSInventory-NG/OCSInventory-Server/stargazers) for automated cross-platform hardware/software inventory collection and package deployment across endpoint fleets.
- **[Landscape Client / Canonical Landscape](https://github.com/canonical/landscape-client)** [![GitHub stars](https://img.shields.io/github/stars/canonical/landscape-client?style=social&color=white)](https://github.com/canonical/landscape-client/stargazers) for managing, patching, and auditing fleets of Ubuntu Linux desktops and servers.
- Many community **FleetDM GitOps query packs** and **OpenTelemetry OpAMP supervisor implementations** for automated fleet governance.



**Frameworks for building custom systems**: Combine **Fleet (FleetDM) + Osquery** (cross-platform MDM & live queries) with **OpenTelemetry OpAMP** (telemetry agent control), **Tactical RMM / MeshCentral** (remote support & patching), and **Wazuh** (endpoint security & compliance) for a complete open-source endpoint fleet management stack.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Endpoint fleet management and RMM agents operate with root/SYSTEM privileges and remote execution capabilities; always enforce mutual TLS (mTLS), code signing, MFA, and least-privilege RBAC to prevent supply-chain or lateral-movement attacks.

- Pushing untested agent updates, MDM profiles, or automated patches simultaneously across an entire fleet can cause widespread outages; always use staged canary rings and rollback safeguards.



## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Endpoint-Agent-Fleet-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Endpoint-Agent-Fleet-Management&type=date&legend=top-left)

---

**Made for IT administrators, SREs, security engineers, and open-source builders.**  

Let's make endpoint and agent fleet management more open, automated, and secure.

## 💖 Support

Thank you for exploring **Awesome Endpoint & Agent Fleet Management**! If you found this curated directory helpful, please consider **starring**, **forking**, and **sharing** this repository with your team and community.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
