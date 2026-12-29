# Practice Lab 1: VLAN, DHCP, and SSH Configuration

## 📌 Overview
This lab demonstrates the design and configuration of a multi-department enterprise network using **Cisco Packet Tracer**. It integrates **Inter-VLAN Routing (Router-on-a-Stick)**, automated IP allocation via **DHCP**, and secure remote device management using **SSHv2**.

---

## 🛠️ Network Topology & Devices
* **1x Cisco 2911 Router (`Router0`)**: Handles Inter-VLAN routing (`802.1Q`), DHCP pools, and SSH remote access.
* **1x Cisco 2960 Distribution Switch (`Switch5`)**: Connects the core router to access-layer switches via Trunk links.
* **4x Cisco 2960 Access Switches (`Switch1` – `Switch4`)**: Segments end-user devices into four distinct departments.
* **8x End Devices (`PC0` – `PC7`)**: Configured to obtain IPv4 addresses dynamically via DHCP.

### 🖼️ Topology Diagram
<img width="1917" height="1078" alt="Screenshot 2026-12-30 005445" src="https://github.com/user-attachments/assets/31651cf0-747f-4425-9e71-07175aff776e" />



---

## 📊 IP Addressing & VLAN Table

| Department | VLAN ID | Access Switch | Router Sub-Interface | Gateway IP | Subnet Mask | DHCP Pool Name | Excluded IPs |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **IT** | `VLAN 10` | `Switch1` | `Gig0/0.10` | `192.168.10.1` | `255.255.255.0` | `VLAN10_POOL` | `.1` – `.5` |
| **HR** | `VLAN 20` | `Switch2` | `Gig0/0.20` | `192.168.20.1` | `255.255.255.0` | `VLAN20_POOL` | `.1` – `.5` |
| **SALE** | `VLAN 30` | `Switch3` | `Gig0/0.30` | `192.168.30.1` | `255.255.255.0` | `VLAN30_POOL` | `.1` – `.5` |
| **ADMIN** | `VLAN 40` | `Switch4` | `Gig0/0.40` | `192.168.40.1` | `255.255.255.0` | `VLAN40_POOL` | `.1` – `.5` |

---

## ⚙️ Key Configurations

### 1. Distribution Switch (`Switch5`) – VLANs & Trunking
```cisco
vlan 10
 name IT
vlan 20
 name HR
vlan 30
 name SALE
vlan 40
 name ADMIN
exit

interface gigabitEthernet 0/1
 switchport mode trunk
exit

interface range fastEthernet 0/1 - 4
 switchport mode trunk
end
write memory
```

### 2. Access Switches (`Switch1` – `Switch4`) – Access Ports & Uplinks
*(Example for `Switch1` - VLAN 10; repeated for VLAN 20, 30, and 40 on `Switch2`–`Switch4`)*
```cisco
vlan 10
 name IT
exit

interface range fastEthernet 0/1 - 2
 switchport mode access
 switchport access vlan 10
exit

interface gigabitEthernet 0/1
 switchport mode trunk
end
write memory
```

### 3. Core Router (`Router0`) – Sub-Interfaces, DHCP & SSH
```cisco
enable
configure terminal
hostname R1-CORE

! Enable Physical Interface
interface gigabitEthernet 0/0
 no shutdown
exit

! Configure 802.1Q Sub-Interfaces
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
interface gigabitEthernet 0/0.40
 encapsulation dot1Q 40
 ip address 192.168.40.1 255.255.255.0
exit

! Configure DHCP Pools
ip dhcp excluded-address 192.168.10.1 192.168.10.5
ip dhcp pool VLAN10_POOL
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1

ip dhcp excluded-address 192.168.20.1 192.168.20.5
ip dhcp pool VLAN20_POOL
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1

ip dhcp excluded-address 192.168.30.1 192.168.30.5
ip dhcp pool VLAN30_POOL
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1

ip dhcp excluded-address 192.168.40.1 192.168.40.5
ip dhcp pool VLAN40_POOL
 network 192.168.40.0 255.255.255.0
 default-router 192.168.40.1
exit

! Configure SSHv2
enable secret Admin@2026
ip domain-name zonkhmer.org
username admin secret Ssh@2026
crypto key generate rsa
! Modulus: 1024
ip ssh version 2

line vty 0 4
 transport input ssh
 login local
end
write memory
```

---

## ✅ Verification & Testing

### 1. DHCP IP Allocation
<!-- 📌 ទាញរូបភាព PC ទទួលបាន IP ពី DHCP មកទម្លាក់ត្រង់នេះ (Drag & Drop DHCP Image Here) -->


### 2. Inter-VLAN Ping Test
<!-- 📌 ទាញរូបភាពលទ្ធផល Ping ឆ្លង VLAN មកទម្លាក់ត្រង់នេះ (Drag & Drop Ping Image Here) -->


### 3. SSH Remote Access Test
<!-- 📌 ទាញរូបភាពលទ្ធផល SSH ចូល Router មកទម្លាក់ត្រង់នេះ (Drag & Drop SSH Image Here) -->

