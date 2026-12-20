# Awesome-Mobile-Device-Management-MDM

# Top Mobile Device Management (MDM) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Unified Endpoint Management (UEM), Apple MDM / ADE & DDM, Android Enterprise / Kiosk Lockdown & Zero-Touch Provisioning*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile Device Management (MDM)**. These systems automate zero-touch enrollment, device security posture enforcement, silent application deployment, configuration profile distribution, OS patch management, and remote lock/wipe across iOS, iPadOS, Android, macOS, Windows, and Linux endpoints.

**Examples** include Deel Mobile Device Management (MDM), Jamf Pro, Kandji, Mosyle, Hexnode, Microsoft Intune, Addigy, JumpCloud MDM, Rippling Device Management, and FleetDM (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted Apple MDM & Declarative Device Management (NanoMDM, NanoHUB, Zentral), open-source Android EMM and kiosk launchers (Headwind MDM, Flyve MDM), multi-OS MDM servers (Fleet, VaanarSena), and SCEP PKI / Munki package servers — ideal for IT administrators, security engineers, and DevOps teams managing device fleets without per-device vendor lock-in.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Deel Mobile Device Management (MDM)](https://deel.com)**  
  Global IT and device lifecycle platform automating pre-configured laptop/mobile procurement, MDM policy enrollment, and offboarding retrieval for remote teams.

- **[Jamf Pro](https://jamf.com)**  
  Enterprise Apple ecosystem management platform offering Automated Device Enrollment (ADE), Declarative Device Management (DDM), and zero-touch macOS/iOS/iPadOS security.

- **[Kandji](https://kandji.io)**  
  Apple-first MDM and endpoint security solution featuring automated compliance templates (CIS, NIST), zero-touch deployment, and self-healing remediation.

- **[Mosyle](https://mosyle.com)**  
  Unified Apple MDM, endpoint security, identity management, and patch automation platform built for enterprise and education fleets.

- **[Hexnode UEM](https://hexnode.com)**  
  Cross-platform Unified Endpoint Management suite supporting iOS, Android, Windows, macOS, tvOS, and rugged kiosk lockdown configurations.

- **[Microsoft Intune](https://microsoft.com)**  
  Cloud-based endpoint management and zero-trust conditional access platform spanning Windows, Android Enterprise, iOS/iPadOS, macOS, and Linux.

- **[Addigy](https://addigy.com)**  
  Multi-tenant cloud Apple MDM and live RMM platform engineered for distributed IT teams and Managed Service Providers (MSPs).

- **[JumpCloud MDM](https://jumpcloud.com)**  
  Open directory-integrated MDM platform unifying cross-OS device management (macOS, Windows, Linux, iOS, Android) with SSO and conditional access.

- **[Rippling Device Management](https://rippling.com)**  
  HR-connected IT asset and MDM suite automating zero-touch device shipping, security policy enforcement, and one-click offboarding wipes.

- **[Fleet (FleetDM Cloud)](https://fleetdm.com)**  
  GitOps-driven, open-core device management and osquery telemetry platform managing macOS, Linux, Windows, ChromeOS, iOS, and Android fleets.

## Open-Source GitHub Projects

- **[Fleet (`fleetdm/fleet`)](https://github.com/fleetdm/fleet)**  
  MIT-licensed open-source device management and security telemetry platform powered by osquery and NanoMDM supporting macOS, Linux, Windows, iOS, iPadOS, Android, and ChromeOS.

- **[NanoMDM (`micromdm/nanomdm`)](https://github.com/micromdm/nanomdm)**  
  Minimalist, horizontally scalable open-source Apple MDM server and Go library supporting APNs push notifications, multi-tenancy, and MySQL/PostgreSQL backends.

- **[NanoHUB (`micromdm/nanohub`)](https://github.com/micromdm)**  
  Modern Go library and reference server unifying NanoMDM, NanoCMD, and KMFDDM (Apple Declarative Device Management) into a single Apple MDM server.

- **[NanoDEP (`micromdm/nanodep`)](https://github.com/micromdm)**  
  Open-source Go tools and libraries for integrating with Apple's Automated Device Enrollment (ADE / DEP) APIs for zero-touch out-of-box provisioning.

- **[Headwind MDM (`h-mdm/hmdm-server` & `hmdm-android`)](https://github.com/h-mdm/hmdm-server)**  
  Apache-2.0 open-source Mobile Device Management server and Android kiosk launcher enabling silent APK installation, remote control, and corporate device lockdown.

- **[VaanarSena (`dmdhrumilmistry/VaanarSena`)](https://github.com/dmdhrumilmistry/VaanarSena)**  
  Apache-2.0 self-hosted cross-platform MDM server written in Go supporting native Apple MDM, Windows Policy CSP, Android Management API, and Linux agents with BYOD privacy enforcement.

- **[Zentral (`zentralopensource/zentral`)](https://github.com)**  
  Open-source event-driven Apple MDM and endpoint security orchestration platform built on Python/Django combining NanoMDM, osquery, Santa, and Munki.

- **[Flyve MDM](https://github.com)**  
  Open-source cross-platform mobile device management suite integrating with GLPI IT asset inventory for remote lock/wipe, app deployment, and policy enforcement.

- **[Munki (`munki/munki`)](https://github.com)**  
  Industry-standard open-source macOS managed software installation, self-service app catalog, and patch management system widely paired with open-source Apple MDMs.

- **[SCEP Server (`micromdm/scep`)](https://github.com/micromdm)**  
  Open-source Simple Certificate Enrollment Protocol (SCEP) server written in Go for issuing device identity certificates during MDM profile enrollment.

- **[SOFA (`macadmins/sofa`)](https://github.com)**  
  Open-source Simple Organized Feed for Apple Software Updates providing machine-readable JSON feeds of macOS/iOS security releases and CVEs for MDM compliance.

- **[Nudge (`macadmins/nudge`)](https://github.com)**  
  Open-source Swift utility encouraging and enforcing timely macOS operating system updates alongside MDM declarative update policies.

- **[Santa (`northpolesec/santa`)](https://github.com)**  
  Open-source binary authorization and execution control system for macOS managed via MDM configuration profiles to block untrusted software.

- **[Commandment](https://github.com)**  
  Lightweight open-source Apple MDM server written in Python for managing iOS and macOS device enrollments and configuration profiles.

- **[Cortex / Tactical RMM & MeshCentral](https://github.com)**  
  Self-hosted open-source remote device management, remote desktop, terminal, and inventory platform supporting Linux, Windows, macOS, and Android endpoints.

- **[OpenTAKServer & Meshtastic Device Configurators](https://github.com/petarov/awesome-mdm-dev)**  
  Open-source field device provisioning tools and curated Apple/Android MDM protocol specifications (`awesome-mdm-dev`) for custom EMM builders.

### Additional Strong Open-Source Options

- **[MicroMDM (`micromdm/micromdm`)](https://github.com/micromdm/micromdm)** for the foundational DevOps-friendly Go Apple MDM server (succeeded by the NanoMDM/NanoHUB suite).
- **[activeMDM (`abstractec/activeMDM`)](https://github.com/abstractec/activeMDM)** for a lightweight PHP/MongoDB open-source iOS and macOS MDM payload and APNs server.
- **[Squirrel (`micromdm/squirrel`)](https://github.com/micromdm)** for a minimalist Go HTTP server hosting Munki software repositories.
- **[osquery (`osquery/osquery`)](https://github.com)** for SQL-powered endpoint instrumentation, compliance auditing, and hardware/software inventory across OS platforms.
- **[GLPI (`glpi-project/glpi`)](https://github.com)** for comprehensive open-source IT Asset Management (ITAM) and CMDB pairing with mobile and desktop inventory agents.

**Frameworks for building custom systems**: Combine **Fleet** or **NanoHUB / NanoMDM** (for Apple MDM & DDM) with **Headwind MDM** (for Android kiosk/EMM), **SCEP Server**, **Munki + Nudge**, and **osquery** for a complete, zero-per-seat-fee unified endpoint management stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Mobile Device Management (MDM) platforms holding administrative control, APNs push certificates, or device location/inventory telemetry must enforce mutual TLS, hardware-backed certificate PKI, strict RBAC, and compliance with GDPR, HIPAA, SOC 2, and employee BYOD privacy laws.
- Self-hosted open-source Apple MDM servers require an Apple Business Manager / Apple School Manager account and valid Apple Push Notification service (APNs) certificates.

---

**Made for IT administrators, endpoint security engineers, MacAdmins, DevOps teams, and open-source builders.**  
Let's make mobile device management and endpoint security more open, scriptable, and transparent.
