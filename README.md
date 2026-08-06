# CCNA-Network-VLSM-Subnetting-Static-Routing-Lab
Cisco Packet Tracer lab demonstrating VLSM subnetting, router interface configuration, static routing, and end-to-end connectivity verification.

## 📋 Overview
This lab subnets a single 192.168.5.0/24 network into five variably-sized subnets (VLSM) to fit four LANs of different host requirements plus a point-to-point router link, then configures static routing between two routers so all LANs can reach each other.


## 🗺️ Topology

![Topology Diagram](topology.png)


**Devices:** R1, R2 (point-to-point link between them), 4 LANs (LAN1–LAN4), PC1–PC4

---

## 🧮 VLSM Subnetting Plan

Parent network: **192.168.5.0/24**

| Network | Hosts Needed | Subnet | Mask |
|---|---|---|---|
| LAN2 | 64 | 192.168.5.0/25 | 255.255.255.128 |
| LAN1 | 45 | 192.168.5.128/26 | 255.255.255.192 |
| LAN3 | 14 | 192.168.5.192/28 | 255.255.255.240 |
| LAN4 | 9 | 192.168.5.208/28 | 255.255.255.240 |
| R1–R2 Link | 2 | 192.168.5.224/30 | 255.255.255.252 |


---

## 🖥️ IP Address Assignments

**PCs — first usable address in each subnet:**

| PC | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 (LAN1) | 192.168.5.129 | 255.255.255.192 | 192.168.5.190 |
| PC2 (LAN2) | 192.168.5.1 | 255.255.255.128 | 192.168.5.126 |
| PC3 (LAN3) | 192.168.5.193 | 255.255.255.240 | 192.168.5.206 |
| PC4 (LAN4) | 192.168.5.209 | 255.255.255.240 | 192.168.5.222 |

**Router interfaces — last usable address in each subnet:**

| Router | Interface | IP Address | Mask |
|---|---|---|---|
| R1 | G0/0 (LAN1) | 192.168.5.190 | /26 |
| R1 | G0/1 (LAN2) | 192.168.5.126 | /25 |
| R2 | G0/0 (LAN3) | 192.168.5.206 | /28 |
| R2 | G0/1 (LAN4) | 192.168.5.222 | /28 |
| R1 | Point-to-point (G0/0/0) | 192.168.5.225 | /30 |
| R2 | Point-to-point (G0/0/0) | 192.168.5.226 | /30 |

*Note: gateways use the last usable address per subnet rather than the first — a valid design choice as long as it's applied consistently, which it is here.*

---

## ⚙️ Static Route Configuration

**R1:**
```
ip route 192.168.5.192 255.255.255.240 192.168.5.226
ip route 192.168.5.208 255.255.255.240 192.168.5.226
```

**R2:**
```
ip route 192.168.5.0 255.255.255.128 192.168.5.225
ip route 192.168.5.128 255.255.255.192 192.168.5.225
```


Full configs: see [`/configs`](./configs)

---

## ✅ Verification
```
show ip interface brief
show ip route
ping 192.168.5.193
ping 192.168.5.209
```


Screenshots: see [`/screenshots`](./screenshots)



