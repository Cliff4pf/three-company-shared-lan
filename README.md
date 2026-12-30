# Shared Office Network Design

Secure, segmented network design for three small companies sharing one office and one ISP connection.

## Contents

- [Problem](#problem)
- [Proposed solution](#proposed-solution)
- [Bill of materials](#bill-of-materials-draft)
- [Security measures](#security-measures)
- [Limitations and future work](#limitations-and-future-work)
- [Repository contents](#repository-contents)

---

## Problem

Three small companies share an office and sit on the same flat LAN, connected wirelessly, with internet from a single ISP. Nothing separates them, so any device can see any other device. There is a need to **logically separate the companies** and to **protect the network from both internal and external threats**.

### Current environment

| Item | Detail |
|---|---|
| Users | 3 companies, 1 main desktop each, plus staff phones and some laptops |
| Internet | One ISP line, 40 Mbps (assumed; to be confirmed with the ISP) |
| Network gear | One ISP-supplied all-in-one router / access point / switch |
| Shared resources | One printer |
| Power | A few UPS units |
| Environment | Airport-area office (possible electromagnetic interference) |

### Requirements

- Each company can reach only its own devices and resources.
- Everyone can print on the shared printer, and nothing else is shared.
- Phones and laptops land in the correct company network automatically.
- The network is protected from outside attacks and from other tenants.
- The 40 Mbps line is shared fairly so one user cannot starve the others.
- Critical network gear stays up through short power cuts.

---

## Proposed solution

Replace the flat network with a **VLAN-segmented design** built around a router with a stateful firewall, a managed switch and a VLAN-capable access point. The ISP box is put in bridge mode (or behind the new router) and its Wi-Fi is switched off.

### Topology

```mermaid
flowchart TD
    ISP[ISP line / ONT] --> R[Router + stateful firewall]
    R -- "802.1Q trunk" --> SW[Managed PoE switch]
    SW -- "trunk (PoE)" --> AP[VLAN-capable AP]
    SW -- "access VLAN 10" --> PCA[Company A PC]
    SW -- "access VLAN 20" --> PCB[Company B PC]
    SW -- "access VLAN 30" --> PCC[Company C PC]
    SW -- "access VLAN 40" --> PR[Shared printer]
    AP -. "SSID A / VLAN 10" .-> DA["Company A phones & laptops"]
    AP -. "SSID B / VLAN 20" .-> DB["Company B phones & laptops"]
    AP -. "SSID C / VLAN 30" .-> DC["Company C phones & laptops"]
    AP -. "Guest SSID / VLAN 50" .-> DG[Visitors]
```

### VLAN and IP plan

| VLAN | Purpose | Subnet | Gateway |
|---|---|---|---|
| 10 | Company A | `10.10.10.0/24` | `10.10.10.1` |
| 20 | Company B | `10.10.20.0/24` | `10.10.20.1` |
| 30 | Company C | `10.10.30.0/24` | `10.10.30.1` |
| 40 | Shared services (printer) | `10.10.40.0/24` | `10.10.40.1` |
| 50 | Guest | `10.10.50.0/24` | `10.10.50.1` |
| 99 | Management | `10.10.99.0/24` | `10.10.99.1` |

Each VLAN has its own DHCP scope. The printer uses a static IP or DHCP reservation (for example `10.10.40.10`).

### Wi-Fi

- One SSID per company, each mapped to its VLAN, each with its own WPA2/WPA3 passphrase.
- Client isolation enabled so devices on the same SSID cannot reach each other directly.
- Guest SSID with internet-only access and a bandwidth cap.
- WPS disabled.
- MAC filtering is **not** relied on, because phones randomise their MAC addresses.

### Firewall policy

Default deny between VLANs.

| From | To | Action |
|---|---|---|
| Company VLANs (10, 20, 30) | Internet | **Allow** |
| Company VLANs (10, 20, 30) | Printer (VLAN 40), print ports only (`9100`, `631`, `515`) | **Allow** |
| Company VLAN | Another company VLAN | **Deny** |
| Printer VLAN | Any | **Deny** (cannot initiate connections) |
| Guest VLAN | Internet only | **Allow**; everything internal denied |
| Management VLAN | Router, switch, AP admin | **Allow** |
| Any other VLAN | Management VLAN | **Deny** |
| Internet | Internal | **Deny** unsolicited inbound traffic |

### Bandwidth management

- Fair queuing (FQ-CoDel / SQM) on the router so no single user dominates.
- Each company gets roughly one third of the line as a guaranteed share, with bursting into unused capacity.
- Guest VLAN is hard-capped.

### Company resources

Each company keeps its shared files on its own PC or a small NAS in its own VLAN. VLAN isolation is the first layer; per-user accounts on the share are the second, so being on the right network is not the only protection.

### Printer

The printer sits in VLAN 40 with a static address. Company PCs are configured with that IP. Because mDNS/Bonjour discovery does not cross VLANs, phones either use the printer's IP directly or an mDNS reflector on the router.

### Power

UPS protection goes on the ISP terminal/ONT, router, switch and AP (low draw, long runtime). Desktops get their own UPS or surge protection. The printer is **not** put on a UPS, because laser printers have a high start-up draw.

### Cabling

- **Baseline:** Cat6 UTP, kept away from mains cabling, fluorescent ballasts and heavy motors.
- **Option:** shielded (F/UTP) cable, shielded jacks and a grounded patch panel, **only if** a site survey shows interference. Shielding that is not grounded end to end can perform worse than UTP.

---

## Bill of materials (draft)

| Item | Qty | Notes |
|---|---|---|
| Router with stateful firewall, VLANs, per-VLAN DHCP, queue management | 1 | Mini enterprise-class unit |
| Managed PoE switch, 8 to 16 ports, 802.1Q | 1 | 16 ports leaves room to grow |
| VLAN-capable access point (multi-SSID) | 1 | Powered over PoE |
| Cat6 cable, keystone jacks, face plates, patch cables | As needed | Cable management and labels included |
| UPS units | As needed | Sized for router, switch, AP |
| Wall cabinet or small rack | 1 | Optional |

> Costs and brands to be added after quotes.

---

## Security measures

- Default deny between all VLANs.
- Strong, unique admin passwords; remote admin from the WAN disabled.
- Admin interfaces reachable only from the management VLAN.
- Firmware kept up to date; router and switch configs backed up.
- Unused switch ports disabled.
- Optional: DHCP lease and firewall-drop logging for troubleshooting.

---

## Limitations and future work

- A single router, switch and AP are single points of failure.
- Isolation depends on correct VLAN and firewall configuration, so changes should be tested.
- Content filtering, VPN access and intrusion detection would need a dedicated firewall appliance or additional router features.
- A site survey is needed to confirm Wi-Fi coverage and whether shielded cabling is justified.

---

## Repository contents

```text
.
├── README.md
├── docs/            # IP plan, firewall rules, bill of materials, test plan
├── diagrams/        # Topology diagrams
└── configs/         # Sanitised device configurations (no passwords)
```

---

## Author

Cliff Mutua Musembi, [@Cliff4pf](https://github.com/Cliff4pf)
