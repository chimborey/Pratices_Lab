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

# Practice Lab 2: 6-VLAN Enterprise Network with DHCP and Inter-Router Routing

## 📌 Overview
This lab demonstrates a multi-department network architecture in **Cisco Packet Tracer** featuring **6 segmented departments (VLAN 10 – VLAN 60)**, **Router-on-a-Stick (`802.1Q`)**, automated IP allocation via **DHCP**, and inter-router connectivity between `Router1` and `Router2`.

---

## 🛠️ Network Topology & Devices
* **1x Cisco 2911 Core Router (`Router1`)**: Handles Inter-VLAN routing (`802.1Q`) and multi-pool DHCP services.
* **1x Cisco 2911 Remote/WAN Router (`Router2`)**: Connects to `Router1` via a point-to-point `/30` link (`10.0.0.0/30`).
* **1x Cisco 2960 Access Switch (`Switch6`)**: Segments 6 department hosts into separate VLANs and uplinks via a Trunk port.
* **6x End Devices (`PC8` – `PC13`)**: Dynamically configured via DHCP across 6 VLAN subnets.

### 🖼️ Topology Diagram
<img width="1916" height="1072" alt="Screenshot 2026-12-30 012211" src="https://github.com/user-attachments/assets/5c5dd89a-b579-4ec4-9c9a-a32724be278d" />


---

## 📊 IP Addressing & VLAN Table

| Department | Host | VLAN ID | Switch Port | Router Interface | Gateway / IP | Subnet Mask | DHCP Pool | Excluded IPs |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **IT** | `PC8` | `VLAN 10` | `Fa0/1` | `Gig0/0.10` | `192.168.10.1` | `255.255.255.0` | `VLAN10_POOL` | `.1` – `.5` |
| **HR** | `PC9` | `VLAN 20` | `Fa0/2` | `Gig0/0.20` | `192.168.20.1` | `255.255.255.0` | `VLAN20_POOL` | `.1` – `.5` |
| **SALE** | `PC10` | `VLAN 30` | `Fa0/3` | `Gig0/0.30` | `192.168.30.1` | `255.255.255.0` | `VLAN30_POOL` | `.1` – `.5` |
| **UX/UI** | `PC12` | `VLAN 40` | `Fa0/4` | `Gig0/0.40` | `192.168.40.1` | `255.255.255.0` | `VLAN40_POOL` | `.1` – `.5` |
| **ADMIN** | `PC13` | `VLAN 50` | `Fa0/5` | `Gig0/0.50` | `192.168.50.1` | `255.255.255.0` | `VLAN50_POOL` | `.1` – `.5` |
| **ACC** | `PC11` | `VLAN 60` | `Fa0/6` | `Gig0/0.60` | `192.168.60.1` | `255.255.255.0` | `VLAN60_POOL` | `.1` – `.5` |
| **Router Link** | `R1 ↔ R2` | — | — | `Gig0/1 ↔ Gig0/1` | `10.0.0.1` / `.2` | `255.255.255.252` | — | — |

---

## ⚙️ Key Configurations

### 1. Access Switch (`Switch6`) – VLANs, Access Ports & Trunk
```cisco
vlan 10
 name IT
vlan 20
 name HR
vlan 30
 name SALE
vlan 40
 name UXUI
vlan 50
 name ADMIN
vlan 60
 name ACC
exit

interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
interface fa0/3
 switchport mode access
 switchport access vlan 30
interface fa0/4
 switchport mode access
 switchport access vlan 40
interface fa0/5
 switchport mode access
 switchport access vlan 50
interface fa0/6
 switchport mode access
 switchport access vlan 60
exit

interface gigabitEthernet 0/1
 switchport mode trunk
end
write memory
```

### 2. Core Router (`Router1`) – Sub-Interfaces, DHCP & Routing
```cisco
enable
configure terminal
hostname R1-CORE

! Enable Physical LAN Interface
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
interface gigabitEthernet 0/0.50
 encapsulation dot1Q 50
 ip address 192.168.50.1 255.255.255.0
interface gigabitEthernet 0/0.60
 encapsulation dot1Q 60
 ip address 192.168.60.1 255.255.255.0
exit

! Configure Inter-Router Link
interface gigabitEthernet 0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
exit

! Configure DHCP Pools (VLAN 10 - 60)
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

ip dhcp excluded-address 192.168.50.1 192.168.50.5
ip dhcp pool VLAN50_POOL
 network 192.168.50.0 255.255.255.0
 default-router 192.168.50.1

ip dhcp excluded-address 192.168.60.1 192.168.60.5
ip dhcp pool VLAN60_POOL
 network 192.168.60.0 255.255.255.0
 default-router 192.168.60.1
end
write memory
```

### 3. Remote Router (`Router2`) – Interface & Return Route
```cisco
enable
configure terminal
hostname R2-REMOTE

interface gigabitEthernet 0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
exit

! Static Return Route to all 6 VLAN Subnets
ip route 192.168.0.0 255.255.0.0 10.0.0.1
end
write memory
```

---
