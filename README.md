# Festivity Junction — Temporary Event Network Design

![University](https://img.shields.io/badge/University-Portsmouth-0072CE?style=flat-square)
![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7?style=flat-square)
![Status](https://img.shields.io/badge/Status-Coursework%20Complete-success?style=flat-square)
![License](https://img.shields.io/badge/License-Educational%20Use-lightgrey?style=flat-square)

> A temporary, high-density network design proposal for a 3-day outdoor music and crafts festival, produced as networking coursework at the University of Portsmouth.

---

## Overview

This repository contains a network design proposal, written from the perspective of a fictional network vendor, **EventCore Networks Ltd. ("Secure Connectivity for Live Events")**, tendering to build a temporary network for **Festivity Junction**, a 3-day music and crafts festival (4–6 June 2026) at the Royal Cornwall Events Centre, Whitecross, Wadebridge.

The project was developed to demonstrate the design and justification of a **temporary, high-density enterprise network** for a large-scale outdoor event, covering roughly 35,000 visitors and 1,000 staff per day, across multiple functional zones (public area, VIP area, catering/stalls, ticketing, and two performance stages).

**Purpose of the project:**
- Design a network capable of supporting high concurrent user density, wired and wireless access, EPOS/payment systems, information kiosks, and electronic ticket scanning.
- Apply real Cisco hardware selections (routing, firewall, core/distribution switching, wireless access points) to a realistic client brief.
- Produce supporting professional deliverables: a logical/physical network design in Cisco Packet Tracer, a design/justification presentation, and a client-facing invoice.

**Networking concepts demonstrated:**
- Hierarchical network design (edge router → firewall → core switch → zone-based distribution switches)
- Wired (copper, Cat6) and wireless (Wi-Fi 6) access for a high-density temporary deployment
- Centralised DHCP and DNS services
- Traffic segregation by SSID/VLAN (public, staff, VIP, and operational traffic)
- Perimeter security using a dedicated firewall appliance
- Physical/environmental security for outdoor network equipment (IP67 enclosures, locked cabinets)

---

## Assignment Information

| Field | Detail |
|---|---|
| **University** | University of Portsmouth |
| **Module** | *(add module name/code here)* |
| **Project** | Festivity Junction — Temporary Event Network Design (Group Coursework Project) |
| **Networking Tool** | Cisco Packet Tracer |
| **Project Type** | Group coursework — network design proposal |
| **Academic Level** | BSc (Hons) Computer Science |

> **Note:** The source files identify this as **Group 5** coursework. This repository is maintained and published by Muhammad Shaheer Habib, who served as **Project Manager** on the project (as named on the client invoice), for portfolio purposes.

---

## Project Objectives

- Design a temporary network capable of reliably serving ~35,000 daily visitors, 1,000 staff, and 315+ market stalls over a 3-day event.
- Provide secure, segregated network access for distinct user groups: the public, festival staff, VIP guests, and operational/EPOS systems.
- Ensure mission-critical services (main stage, small stage, lighting, sound, ticketing, and information points) run on **wired** connections for reliability.
- Provide **wireless (Wi-Fi 6)** coverage for staff mobility, VIP guests, and general public use.
- Centralise IP address management and name resolution via dedicated DHCP and DNS servers.
- Protect the network perimeter and internal segments with firewall and VLAN-based segregation.
- Specify weatherproof, outdoor-rated hardware suitable for a 3-day outdoor deployment.
- Produce a costed proposal (invoice) for the client covering hardware, cabling, labour, and logistics.

---

## Network Features

Only features actually implemented in the design are listed:

- **Wired switching hierarchy** — a central Layer 3 core switch aggregating seven zone-based access/distribution switches (one per zone or stage).
- **Inter-VLAN / traffic segregation** — public, staff, VIP, and operational traffic are kept separate using different SSIDs/VLANs so general traffic is not exposed to sensitive systems (e.g. EPOS, DNS).
- **Wireless connectivity** — 17 outdoor Wi-Fi 6 access points providing coverage across public, staff, VIP, and stall areas, secured with WPA2 encryption.
- **Centralised DHCP** — a dedicated DHCP server automatically allocates IP addresses across the site.
- **Centralised/internal DNS** — a dedicated internal DNS server resolves local names and reduces reliance on external DNS lookups, reducing exposure to DNS spoofing.
- **Perimeter firewall** — a Cisco ASA 5506-X firewall filters inbound and outbound traffic at the network edge.
- **Wired-first critical infrastructure** — main stage, small stage, lighting, sound, and ticketing systems are hardwired rather than wireless, to avoid interference and outages.
- **Outdoor/weatherproof hardware** — access points and switches are specified in IP67-rated enclosures and locked equipment cabinets for a multi-day outdoor deployment.

---

## Technologies Used

| Category | Technology |
|---|---|
| Design & Simulation | Cisco Packet Tracer (`.pkt`) |
| Core Routing | Cisco ISR4331 Router |
| Firewall / Security | Cisco ASA 5506-X |
| Core Switching | Cisco 3560-24PS (Multilayer Core Switch) |
| Distribution/Access Switching | Cisco 2960-24TT (×7) |
| Wireless | Outdoor Wi-Fi 6 Access Points (×17), WPA2 |
| Services | Centralised DHCP Server, Local DNS Server |
| Cabling | Cat6 copper Ethernet (all-copper backbone design) |
| Enclosures | IP67 weatherproof equipment cabinets, PDUs |
| Documentation | Microsoft Word (`.docx`), Microsoft PowerPoint (`.pptx`) |

---

## Repository Structure

```
Festivity-Junction-Event-Network-Design/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── Cisco_Packet_Tracer/
│   └── UoP_FestivityJunction_NetworkTopology.pkt
│
├── Documentation/
│   └── UoP_FestivityJunction_NetworkInvoice.docx
│
├── Presentation/
│   └── UoP_FestivityJunction_NetworkPresentation.pptx
│
└── Images/
    └── README.md   (placeholder — see Screenshots section)
```

---

## Network Topology

The design follows a simple hierarchical model:

```
        Internet (ISP)
              │
     Cisco ISR4331 Router
              │
      Cisco ASA 5506-X Firewall
              │
     Cisco 3560-24PS Core Switch
              │
 ┌─────┬──────┼──────┬──────┬──────┬──────┐
 │     │      │      │      │      │      │
Zone1 Zone2  Zone3  Zone4  Main   Small  Server
Public Cater/ VIP   Ticket Stage  Stage  Farm
Area  Stalls  Area   Area  Switch Switch (DHCP+
Sw5   Sw4     Sw2    Sw3   Sw1    Sw6     DNS)
```

At the top, a single **ISR4331 router** connects the site to the internet, behind a **Cisco ASA 5506-X firewall** providing perimeter security. Traffic then passes through a **3560-24PS multilayer core switch**, which is the central aggregation point for seven **2960-24TT distribution switches** — one per functional zone (public area, catering/stalls, VIP area, ticketing area, main stage, small stage) and one dedicated to the DHCP/DNS server farm.

Each zone switch fans out to a mix of:
- **Wired endpoints** — information touchscreen kiosks, ticketing PCs, stage lighting/sound PCs
- **Wireless access points** — serving staff smartphones, staff/VIP laptops, and public devices over Wi-Fi 6

The full logical layout (device-by-device) is shown on the **Logical Design** slide of the presentation, and is fully editable/inspectable by opening the `.pkt` file in Cisco Packet Tracer.

---

## IP Addressing

The presentation's design assumptions state that, because of the risk of IP exhaustion during peak traffic (up to ~35,000 concurrent visitor devices plus ~1,000 staff devices), **a /16 subnet is presumed** for the site, providing enough address space for thousands of concurrent connections. IP addresses are allocated automatically via the **centralised DHCP server** rather than being statically assigned to end devices.

Exact per-interface IP addressing as configured on each router, switch, and server is defined inside the Packet Tracer file itself — open `Cisco_Packet_Tracer/UoP_FestivityJunction_NetworkTopology.pkt` and inspect each device's configuration to see the full addressing scheme.

---

## VLAN Configuration

The design segregates traffic into distinct categories using separate SSIDs/VLANs, so that general user traffic is not exposed to sensitive systems:

- **Public traffic** — general festival-goer devices
- **Staff traffic** — festival staff smartphones/laptops
- **VIP traffic** — dedicated, limited-coverage Wi-Fi for VIP guests (to avoid signal leakage into public areas)
- **Operational traffic** — EPOS/payment systems at market stalls, ticketing systems, and information kiosks

The specific VLAN IDs and per-zone switch port assignments are configured within the `.pkt` file; open it in Cisco Packet Tracer to review or modify the exact VLAN table.

---

## Network Security

Security is addressed at both a logical/digital and a physical level:

**Logical / Digital Security**
- **Firewall protection** — a Cisco ASA firewall filters inbound and outbound traffic at the network edge to prevent unauthorised access.
- **Wireless security** — all wireless networks are secured with WPA2 encryption and strong passwords to prevent unauthorised access and interception.
- **Traffic segregation** — public, staff, VIP, and operational traffic are separated by SSID/VLAN so sensitive systems are not exposed to general users.
- **Limited-coverage VIP Wi-Fi** — VIP wireless coverage is deliberately limited to VIP areas to prevent signal leakage and unauthorised log-in attempts from outside those areas.
- **Internal DNS security** — an internal DNS server is used to mitigate the risk of DNS spoofing and to support secure routing of EPOS transactions.

**Physical Security**
- **Server farm isolation** — the DHCP and DNS servers are located in an isolated, secured room/trailer, away from public wireless coverage.
- **Hardwired critical systems** — main stage, small stage, ticketing, and information point systems are hardwired to avoid wireless jamming or interference.
- **Physical protection** — access switches are installed in locked, IP67-rated weatherproof cabinets to prevent tampering, unplugging, or unauthorised connections.

---

## Testing and Validation

The design was built and laid out in Cisco Packet Tracer, which supports interface-level and end-to-end connectivity checks (e.g. Packet Tracer's Simulation Mode and `ping`/`tracert` from end devices). The presentation and invoice do not document a separate, itemised test log, so specific pass/fail test results are not reproduced here — this repository documents the **design and its justification** rather than a formal test report.

To validate the topology yourself:
1. Open the `.pkt` file in Cisco Packet Tracer.
2. Use **Simulation Mode** to trace traffic between end devices (e.g. a public-area PC to the DHCP server, or an information kiosk to the internet cloud) across zones.
3. Use `ping` from device command lines to confirm reachability between zones and to the firewall/router.

---

## Installation

To open and explore this project, you will need **Cisco Packet Tracer** (free for students via the Cisco Networking Academy).

```bash
# 1. Clone the repository
git clone https://github.com/ShaheerHabib12/Festivity-Junction-Event-Network-Design.git

# 2. Open Cisco Packet Tracer, then open the topology file:
Cisco_Packet_Tracer/UoP_FestivityJunction_NetworkTopology.pkt
```

The Word and PowerPoint files can be opened with Microsoft Word / PowerPoint, or any compatible office suite (e.g. LibreOffice, Google Docs/Slides).

---

## Usage

- **`Cisco_Packet_Tracer/`** — open the `.pkt` file to explore the full logical topology, device configurations, VLANs, and IP addressing, and to run simulations.
- **`Presentation/`** — the `.pptx` walks through the brief, assumptions, security design, logical design, physical (site-map) design, invoice, and conclusion.
- **`Documentation/`** — the `.docx` is the itemised client invoice covering hardware, cabling, labour, and logistics for the deployment.

---

## Learning Outcomes

This project demonstrates practical application of:
- Hierarchical network design (edge, core, distribution) for a real-world temporary deployment scenario.
- Justifying hardware and topology choices against a client brief and stated assumptions.
- Balancing wired reliability against wireless flexibility for mission-critical vs. general-use systems.
- Applying network segmentation (VLANs/SSIDs) as a security control.
- Centralising core network services (DHCP, DNS) for manageability at scale.
- Producing professional client-facing documentation (design presentation and costed invoice) alongside the technical build.

---

## Future Improvements

Realistic extensions to this coursework project could include:
- Documenting explicit VLAN IDs and a full IP addressing table directly in this README, exported from the Packet Tracer configuration.
- Adding redundant links or devices (e.g. dual core switches, spanning-tree/failover design) for resilience against single points of failure.
- Formal test documentation (a connectivity/test matrix with pass/fail results from Packet Tracer Simulation Mode).
- Bandwidth/capacity calculations to validate the assumed `/16` addressing and Wi-Fi 6 AP density against real concurrent-user load.
- Network diagrams exported as standalone image assets (see `Images/`) for easier viewing without opening Packet Tracer.

---

## Screenshots

> Screenshots have not been exported yet. Once available, add them to `Images/` and reference them here, for example:
>
> ```markdown
> ![Logical Design](Images/logical-design.png)
> ![Physical Design – Site Overview](Images/physical-design-1.png)
> ![Security Overview](Images/security-overview.png)
> ```

---

## Author

**Muhammad Shaheer Habib**
BSc (Hons) Computer Science
University of Portsmouth

GitHub: [https://github.com/ShaheerHabib12](https://github.com/ShaheerHabib12)

---

## Acknowledgements

This project was developed as part of networking coursework at the **University of Portsmouth**.

---

## License

This repository is shared for **educational and portfolio purposes only**. See [LICENSE](LICENSE) for details.
