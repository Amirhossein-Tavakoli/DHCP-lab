# DHCP Configuration Lab

> **Author:** Amirhossein Tavakoli
> **Tool:** Cisco Packet Tracer
> **Level:** Beginner

---

## 📋 Overview

This lab demonstrates how to configure a Cisco router as a DHCP server for multiple LANs. Clients automatically receive IP addresses, subnet masks, default gateways, and other network parameters without manual configuration.

---

## 🖧 Topology

![Topology](topology.png)

---

## 🎯 Objectives

- Configure DHCP on a Cisco router
- Create multiple DHCP pools
- Configure excluded addresses
- Assign default gateways
- Verify automatic IP assignment
- Test connectivity between clients

---

## 🔧 Devices Used

| Device | Model | Role |
|--------|-------|------|
| R1 | Cisco 2911 | DHCP Server |
| Switch0 | Cisco 2960 | LAN Switch |
| Switch1 | Cisco 2960 | LAN Switch |
| PC0–PC5 | PC-PT | DHCP Clients |

---

## ⚙️ Key Configurations

### DHCP Pool Configuration

```bash
Router(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.9

Router(config)# ip dhcp pool LAN10
Router(dhcp-config)# network 192.168.10.0 255.255.255.0
Router(dhcp-config)# default-router 192.168.10.1
```

### Second DHCP Pool

```bash
Router(config)# ip dhcp excluded-address 192.168.20.1 192.168.20.9

Router(config)# ip dhcp pool LAN20
Router(dhcp-config)# network 192.168.20.0 255.255.255.0
Router(dhcp-config)# default-router 192.168.20.1
```

---

## ✅ Verification Commands

```bash
Router# show ip dhcp binding
Router# show ip dhcp pool
Router# show running-config
```

---

## 🌐 Network Addressing

| Network | Gateway | DHCP Range |
|---------|---------|------------|
| 192.168.10.0/24 | 192.168.10.1 | 192.168.10.10 – 192.168.10.254 |
| 192.168.20.0/24 | 192.168.20.1 | 192.168.20.10 – 192.168.20.254 |

---

## 📁 Files

| File | Description |
|------|-------------|
| `dhcp-lab.pkt` | Cisco Packet Tracer project |
| `topology.png` | Network topology |

---

## 📚 Concepts Covered

- DHCP
- DHCP Pools
- Excluded Addresses
- Automatic IP Assignment
- Default Gateway Configuration 
