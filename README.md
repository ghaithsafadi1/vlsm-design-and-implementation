# 🌐 Packet Tracer – VLSM Design and Implementation Practice (ID: 122)

## 📋 Overview
This lab demonstrates how to design and implement a **Variable Length Subnet Masking (VLSM)** addressing scheme starting from the base network `172.31.103.0/24`. By allocating subnets from largest to smallest host requirement, IPv4 address space is conserved across four LANs and a point-to-point WAN link.

---

## 🎯 Lab Objectives
* **Part 1:** Examine network requirements and determine optimal subnet masks for each LAN and WAN segment.
* **Part 2:** Design a non-overlapping VLSM addressing scheme and document the Subnet Table and Device Addressing Table.
* **Part 3:** Configure IPv4 addressing on `Remote-Site1`, `Sw3`, and `User-4`, then verify end-to-end connectivity across the topology.

---

## 🧮 Part 1: Network Requirements & Subnet Sizing (`172.31.103.0/24`)
A total of **5 subnets** are required:

| Segment | Hosts Required | Host Bits ($h$) | Usable Hosts ($2^h - 2$) | Prefix / Subnet Mask |
| :--- | :---: | :---: | :---: | :--- |
| **Sw1 LAN** | 27 | 5 | 30 | `/27` (`255.255.255.224`) |
| **Sw2 LAN** | 25 | 5 | 30 | `/27` (`255.255.255.224`) |
| **Sw3 LAN** | 14 | 4 | 14 | `/28` (`255.255.255.240`) |
| **Sw4 LAN** | 8 | 4 | 14 | `/28` (`255.255.255.240`) |
| **WAN Link (`Remote-Site1` – `Remote-Site2`)** | 2 | 2 | 2 | `/30` (`255.255.255.252`) |

---

## 📊 Part 2: VLSM Subnet Allocation Table

| Subnet Description | Hosts Needed | Network Address/CIDR | First Usable Host | Last Usable Host | Broadcast Address |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Sw1 LAN** | 27 | `172.31.103.0/27` | `172.31.103.1` | `172.31.103.30` | `172.31.103.31` |
| **Sw2 LAN** | 25 | `172.31.103.32/27` | `172.31.103.33` | `172.31.103.62` | `172.31.103.63` |
| **Sw3 LAN** | 14 | `172.31.103.64/28` | `172.31.103.65` | `172.31.103.78` | `172.31.103.79` |
| **Sw4 LAN** | 8 | `172.31.103.80/28` | `172.31.103.81` | `172.31.103.94` | `172.31.103.95` |
| **WAN Link** | 2 | `172.31.103.96/30` | `172.31.103.97` | `172.31.103.98` | `172.31.103.99` |

---

## 🗂️ Device Addressing Table

### Allocation Guidelines
* **Routers:** First usable IP for LAN interfaces (`Remote-Site1` & `Remote-Site2`); first usable (`Remote-Site1`) and last usable (`Remote-Site2`) for the WAN link.
* **Switches:** Second usable IP in each attached LAN subnet.
* **End Hosts:** Last usable IP in each attached LAN subnet.

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **Remote-Site1** | `G0/0` | `172.31.103.1` | `255.255.255.224` | N/A |
| **Remote-Site1** | `G0/1` | `172.31.103.33` | `255.255.255.224` | N/A |
| **Remote-Site1** | `S0/0/0` | `172.31.103.97` | `255.255.255.252` | N/A |
| **Remote-Site2** | `G0/0` | `172.31.103.65` | `255.255.255.240` | N/A |
| **Remote-Site2** | `G0/1` | `172.31.103.81` | `255.255.255.240` | N/A |
| **Remote-Site2** | `S0/0/0` | `172.31.103.98` | `255.255.255.252` | N/A |
| **Sw1** | `VLAN 1` | `172.31.103.2` | `255.255.255.224` | `172.31.103.1` |
| **Sw2** | `VLAN 1` | `172.31.103.34` | `255.255.255.224` | `172.31.103.33` |
| **Sw3** | `VLAN 1` | `172.31.103.66` | `255.255.255.240` | `172.31.103.65` |
| **Sw4** | `VLAN 1` | `172.31.103.82` | `255.255.255.240` | `172.31.103.81` |
| **User-1** | `NIC` | `172.31.103.30` | `255.255.255.224` | `172.31.103.1` |
| **User-2** | `NIC` | `172.31.103.62` | `255.255.255.224` | `172.31.103.33` |
| **User-3** | `NIC` | `172.31.103.78` | `255.255.255.240` | `172.31.103.65` |
| **User-4** | `NIC` | `172.31.103.94` | `255.255.255.240` | `172.31.103.81` |

---

## 🛠️ Part 3: Device Configurations

### 1. `Remote-Site1` LAN Interfaces
```cisco
Remote-Site1> enable
Remote-Site1# configure terminal
Remote-Site1(config)# interface g0/0
Remote-Site1(config-if)# ip address 172.31.103.1 255.255.255.224
Remote-Site1(config-if)# no shutdown
Remote-Site1(config-if)# exit
Remote-Site1(config)# interface g0/1
Remote-Site1(config-if)# ip address 172.31.103.33 255.255.255.224
Remote-Site1(config-if)# no shutdown
Remote-Site1(config-if)# end
Remote-Site1# copy running-config startup-config
```

### 2. `Sw3` Management SVI & Default Gateway
```cisco
Sw3> enable
Sw3# configure terminal
Sw3(config)# interface vlan 1
Sw3(config-if)# ip address 172.31.103.66 255.255.255.240
Sw3(config-if)# no shutdown
Sw3(config-if)# exit
Sw3(config)# ip default-gateway 172.31.103.65
Sw3(config)# end
Sw3# copy running-config startup-config
```

### 3. `User-4` Host IP Configuration
* **IPv4 Address:** `172.31.103.94`
* **Subnet Mask:** `255.255.255.240`
* **Default Gateway:** `172.31.103.81`

---

## ✅ Verification Checklist
1. Check interface states (`up/up`) on `Remote-Site1` and `Sw3`:
   ```cisco
   show ip interface brief
   ```
2. Verify routing table entries on `Remote-Site1`:
   ```cisco
   show ip route
   ```
3. From **Remote-Site1**, **Sw3**, and **User-4**, verify full reachability by pinging all configured addresses in the Addressing Table (`172.31.103.1`, `.2`, `.30`, `.33`, `.34`, `.62`, `.65`, `.66`, `.78`, `.81`, `.82`, `.94`, `.97`, and `.98`).
