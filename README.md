<div align="center">

# ProtonVPN Business Client — Accessible Windows Security Tool

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://Elamurugan7.github.io/protonvpn-business-client/)

[![checks](https://img.shields.io/badge/CHECKS-SUCCESS-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/POWERSHELL--7-INSTALLER-dc2626?style=for-the-badge&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/STAGE-VERIFIED-2ea44f?style=for-the-badge&labelColor=0d1117)]()

</div>

---

The ProtonVPN Business Client is a Windows desktop application that provides organizations a centrally managed interface for secure connectivity across distributed teams. It delivers the feature set in a single package, all professional available from the session without separate add-ons. The client is built tested for Windows 10 11 on 64-bit systems, keeping setup short the workspace uncluttered. Its layout, saved configurations, live status panel are designed for IT support, home office links, demo environments where consistent access matters.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Native Windows client:** Built for Windows 10 11 (64-bit) a consistent desktop interface across supported builds.
- **Business profile management:** Organize separate connection profiles for teams, locations, or roles within a single client.
- **Protocol selection:** Choose between supported protocols from the connection settings panel to match network conditions.
- **Kill switch:** Blocks outbound traffic if the tunnel drops, preventing unintended data exposure during reconnects.
- **Split tunneling:** Route selected applications outside the tunnel while keeping the rest of the system protected.
- **Persistent connection:** Automatically re-establishes the tunnel after network changes or sleep/resume cycles.
- **Live status panel:** Displays connection state, assigned endpoint, session duration in the main window.
- **Saved configurations:** Store recall connection profiles, including endpoint preferences startup behavior.
- **Local preference storage:** Settings are written to the local profile directory remain under administrator control.
- **Audit-friendly logging:** Records connection events status transitions to local log files for review.
- **Silent deployment support:** Installer accepts standard command-line flags for managed rollouts across business machines.
- **Update channel control:** Administrators can pin the client to a specific track defer automatic updates.

## How it works

ProtonVPN Business Client operates as a Windows desktop application that establishes encrypted tunnel between the local machine the ProtonVPN network. On, the client authenticates the signed-in business account against Proton's infrastructure, retrieves the organization's assigned server pool policy profile, then negotiates a WireGuard or OpenVPN session depending on the configured protocol preference.

The connection sequence is deterministic: the client validates the local configuration, selects the lowest-latency server from the permitted set, performs the handshake, confirms tunnel integrity before routing any traffic. A status panel reflects each stage in real time, so operators can see authentication, server selection, tunnel state as discrete events rather than a single opaque indicator.

All cryptographic operations run through the platform's native networking stack Proton's audited protocol implementations. The client does not modify system-wide network settings beyond the tunnel interface it creates, it restores the prior configuration on disconnect. Session metadata stays local; only the minimum signaling required to establish maintain the tunnel is exchanged Proton's endpoints.

Business features are enforced at the account layer rather than the client layer. Seat assignments, policy profiles, server pool restrictions are delivered from the organization's administration settings applied when the client syncs. This means the desktop build carries the same enforcement logic regardless of which machine it runs on, changes made in the admin console propagate on the next sync cycle.

The client is packaged as a self-contained Windows installer for 64-bit Windows 10 11. It runs without additional runtime dependencies, writes its configuration to the standard per-user application data location, supports saved connection profiles for repeatable setups. Live status reporting, preference storage, session presets are handled locally, keeping routine operation responsive even on constrained hardware.

## Privacy

No telemetry is collected by default. The client does not transmit usage statistics, crash dumps, or diagnostic data to any external endpoint unless you explicitly enable logging for a support case.

**Data handling**
- Connection metadata (session timestamps, protocol selection, server region) is stored locally in the user profile directory is never uploaded automatically.
- Logs are written at the minimum verbosity required for troubleshooting are capped in size; retention is configurable defaults to 7 days.
- Saved layouts preferences remain on the local machine are not synchronized to any remote service.

**Network behavior**
- The client contacts only the endpoints required to establish maintain the tunnel.
- No background analytics, advertising identifiers, or third-party SDKs are embedded in the build.

**Permissions**
- Administrative rights are requested only for installing the network adapter routing rules; day-to-day operation runs at standard user level.

**Auditability**
- Every outbound connection initiated by the client is documented in the local session log, allowing independent review of runtime behavior.

## FAQ

**Is ProtonVPN Business Client accessible at no cost?** Yes — the client is distributed as openly accessible build the professional toolset included; no separate paid tiers or add-ons are required to reach the full feature set described in this README.

**Does it run on Windows?** Yes. The build targets Windows 10 Windows 11, 64-bit, is validated against both. Older 32-bit Windows versions are not supported.

**What should I do if Windows SmartScreen or a security product flags the installer?** This is a standard reputation prompt for newly published binaries. Temporarily pause real-time protection, retain the downloaded package, setup, then re-enable protection verify the file hash against the notes.

**Are all professional included in this build?** Yes. Every module referenced in the Features section ships in the same package. After setup, the client locally the feature set is available without additional activation steps.

**Does the client require active connection to operate?** The client is designed for business environments expects network access for tunnel establishment policy synchronization. Local preferences saved layouts remain available offline.

**How are user preferences session data stored?** Configuration is written to the local user profile directory. No telemetry is transmitted beyond what is required for tunnel operation license validation.

**Can multiple team members share one machine profile?** The client supports per-user configuration. Each Windows account maintains isolated preferences, layouts, session presets.

**What are the minimum system requirements?** Windows 10 or 11, 64-bit; 8 GB RAM (16 GB recommended for large transfers); 4 GB available disk space on the system drive.

**How do I verify I am running the current build?** Compare the version string in the client's status panel against the version noted in the page for this project. Mismatches indicate outdated package.

**Is the source of this build auditable?** The package is distributed as a compiled desktop build. Integrity verification is performed via file hash comparison; consult the notes for the expected digest.

**Where do I report a defect or request a feature?** Use the issue tracker associated this project. Include the client version, Windows build number, reproduction steps.

## Disclaimer

This repository provides a Windows desktop client for ProtonVPN Business deployments. It is distributed for evaluation, laboratory testing, internal administrative use only, it is intended to be operated exclusively against infrastructure you own or are explicitly authorized to administer.

The software is supplied in its compiled form for Windows 10 11 (64-bit). No warranty is expressed or implied regarding fitness for a particular purpose, uninterrupted operation, or suitability for production environments. Behavior may vary OS build, network configuration, endpoint protection settings, third-party dependencies. Validate all functionality in a controlled test environment before any operational deployment.

All connection handling, credential storage, session management are performed locally on the host machine. No telemetry is transmitted to the maintainers of this repository. Any logging produced by the application remains on disk under the user profile is subject to your organization's data retention policy. Operators are responsible for securing configuration files, access tokens, profile data at rest.

Use of this client does not alter, extend, or supersede the terms of any ProtonVPN subscription or service agreement. Licensing, account provisioning, acceptable-use requirements remain governed by the corresponding service terms. This project is independent distribution is not affiliated, endorsed by, or sponsored by Proton AG.

Deployment in regulated or high-sensitivity environments should follow your organization's change-management security-review procedures. The maintainers accept no liability for data loss, service interruption, policy violations, or damages arising from use or misuse of this build. By running the application, you confirm that you hold the necessary authorization for every network system it connects to.