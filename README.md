<div align="center">

# 🚪 Standard ACL Lab

**One rule at the door: block a single host and let everyone else through.**

![Cisco IOS](https://img.shields.io/badge/Cisco-IOS-1BA0D7)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-9.0-orange)
![Security](https://img.shields.io/badge/Security-Standard%20ACL-red)
![Level](https://img.shields.io/badge/Level-CCNA-blue)

![Standard ACL topology](images/topology.svg)

</div>

## 📑 Contents

- [Overview](#-overview)
- [Addressing](#-addressing)
- [The Access List](#-the-access-list)
- [Configuration](#-configuration)
- [How the List Is Read](#-how-the-list-is-read)
- [Run the Lab](#-run-the-lab)
- [Repository Structure](#-repository-structure)

## 🔎 Overview

An **access control list** is a filter on a router interface. A **standard ACL** looks only at the **source IP address** of a packet and then permits or denies it. In this Cisco Packet Tracer lab, three PCs share the network 192.168.1.0/24 and reach **Server0** on 192.168.2.0/24 through **Router0**. Access list **1** is applied inbound on the LAN interface, so the packets of **PC1 (192.168.1.20)** are dropped as they enter the router, while PC0 and PC2 are forwarded.

| Routers | Switches | PCs | Servers | ACLs |
|:---:|:---:|:---:|:---:|:---:|
| 1 (Cisco 2911) | 1 (Catalyst 2960-24TT) | 3 | 1 | 1 standard |

## 🌐 Addressing

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| Router0 | Gi0/0 | 192.168.1.1 | 255.255.255.0 | n/a |
| Router0 | Gi0/1 | 192.168.2.1 | 255.255.255.0 | n/a |
| PC0 | Fa0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | Fa0 | 192.168.1.20 | 255.255.255.0 | 192.168.1.1 |
| PC2 | Fa0 | 192.168.1.30 | 255.255.255.0 | 192.168.1.1 |
| Server0 | Fa0 | 192.168.2.100 | 255.255.255.0 | 192.168.2.1 |

The router has the hostname `R1` inside its configuration. The full link list is in [`docs/cabling.md`](docs/cabling.md).

## 📋 The Access List

| Line | Rule | Effect |
|:---:|---|---|
| 10 | `deny host 192.168.1.20` | Drops every packet from PC1 |
| 20 | `permit any` | Lets all other sources through |

It is applied **inbound** on **Gi0/0**, the interface that faces the PCs.

## ⚙️ Configuration

```cisco
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 ip access-group 1 in
!
interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
!
access-list 1 deny host 192.168.1.20
access-list 1 permit any
```

| Command | Purpose |
|---|---|
| `access-list 1 deny host 192.168.1.20` | Matches the source address of PC1 and denies it |
| `access-list 1 permit any` | Matches every other source and permits it |
| `ip access-group 1 in` | Applies the list to packets entering Gi0/0 |

The full file is in [`configs/`](configs/).

## 🔍 How the List Is Read

![Access list rules](images/rules.svg)

The router checks the lines from top to bottom and stops at the first match. Every list ends with an invisible `deny any`, which is why the `permit any` line is needed to keep the rest of the network working.

## ▶️ Run the Lab

1. Install **Cisco Packet Tracer 9.0** or newer.
2. Clone the repository:
   ```bash
   git clone https://github.com/mohamed-bensakar/Standard-ACL.git
   ```
3. Open `Standard-ACL.pkt` and wait for the link lights to turn green.
4. On **PC0**, open **Desktop > Command Prompt** and run:
   ```text
   C:\> ping 192.168.2.100
   ```
5. Repeat on **PC1** and **PC2**, then follow the [verification guide](docs/verification.md).
6. See [troubleshooting](docs/troubleshooting.md) if the results differ.

## 📂 Repository Structure

```text
Standard-ACL/
├── README.md
├── Standard-ACL.pkt
├── configs/              # running-config of Router0 and Switch0
├── docs/
│   ├── cabling.md
│   ├── verification.md
│   └── troubleshooting.md
└── images/
    ├── topology.svg
    └── rules.svg
```

## 👤 Author

**Mohamed Bensakar** · IT Infrastructure | Networking | Cybersecurity
GitHub: [@mohamed-bensakar](https://github.com/mohamed-bensakar)
