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

# Practice Lab 3: Dual-Branch Inter-VLAN Routing, DHCP, Static Routing, and SSH

## 📌 Overview
This lab demonstrates a dual-branch enterprise network architecture using **Cisco Packet Tracer**. It connects two separate branch offices (`Router3` and `Router4`) via a point-to-point `/30` link, implementing **Inter-VLAN Routing (Router-on-a-Stick)**, multi-pool **DHCP**, **Static Routing**, and secure remote administration via **SSHv2**.

---

## 🛠️ Network Topology & Devices
* **2x Cisco 2911 Branch Routers (`Router3` & `Router4`)**: Perform `802.1Q` Inter-VLAN routing, automated DHCP addressing, static inter-branch routing, and SSH remote access.
* **2x Cisco 2960 Access Switches (`Switch7` & `Switch8`)**: Segment branch hosts into separate VLANs and connect to their respective routers via `802.1Q` Trunk links.
* **4x End Devices (`PC14` – `PC17`)**: Dynamically receive IPv4 configurations via DHCP across four distinct VLANs.

### 🖼️ Topology Diagram
 <img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/f35b59eb-445f-4514-9bc7-1035fb10647f" />

---

## 📊 IP Addressing & VLAN Table

| Branch / Link | Host | VLAN ID | Switch Port | Router Sub-Interface | Gateway / IP | Subnet Mask | DHCP Pool | Excluded IPs |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Inter-Router Link** | `R3 ↔ R4` | — | — | `Gig0/1 ↔ Gig0/1` | `10.0.0.1` / `.2` | `255.255.255.252` | — | — |
| **Branch 1 (`Router3`)** | `PC14` | `VLAN 10` | `Fa0/1` | `Gig0/0.10` | `192.168.10.1` | `255.255.255.0` | `VLAN10_POOL` | `.1` – `.5` |
| **Branch 1 (`Router3`)** | `PC15` | `VLAN 20` | `Fa0/2` | `Gig0/0.20` | `192.168.20.1` | `255.255.255.0` | `VLAN20_POOL` | `.1` – `.5` |
| **Branch 2 (`Router4`)** | `PC16` | `VLAN 30` | `Fa0/3` | `Gig0/0.30` | `192.168.40.1` | `255.255.255.0` | `VLAN30_POOL` | `.1` – `.5` |
| **Branch 2 (`Router4`)** | `PC17` | `VLAN 40` | `Fa0/4` | `Gig0/0.40` | `192.168.50.1` | `255.255.255.0` | `VLAN40_POOL` | `.1` – `.5` |

---

## ⚙️ Key Configurations

### 1. Branch 1 Switch (`Switch7`) – VLAN 10, VLAN 20 & Trunk
```cisco
vlan 10
 name DEPT10
vlan 20
 name DEPT20
exit

interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
exit

interface gigabitEthernet 0/1
 switchport mode trunk
end
write memory
```

### 2. Branch 2 Switch (`Switch8`) – VLAN 30, VLAN 40 & Trunk
```cisco
vlan 30
 name DEPT30
vlan 40
 name DEPT40
exit

interface fa0/3
 switchport mode access
 switchport access vlan 30
interface fa0/4
 switchport mode access
 switchport access vlan 40
exit

interface gigabitEthernet 0/1
 switchport mode trunk
end
write memory
```

### 3. Branch 1 Router (`Router3`) – Sub-Interfaces, DHCP, Static Route & SSH
```cisco
enable
configure terminal
hostname R3-BRANCH1

! Enable LAN Interface & Configure 802.1Q Sub-Interfaces
interface gigabitEthernet 0/0
 no shutdown
exit

interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
exit

! Configure Inter-Router Link
interface gigabitEthernet 0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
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
exit

! Configure Static Routes to Branch 2
ip route 192.168.40.0 255.255.255.0 10.0.0.2
ip route 192.168.50.0 255.255.255.0 10.0.0.2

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

### 4. Branch 2 Router (`Router4`) – Sub-Interfaces, DHCP, Static Route & SSH
```cisco
enable
configure terminal
hostname R4-BRANCH2

! Enable LAN Interface & Configure 802.1Q Sub-Interfaces
interface gigabitEthernet 0/0
 no shutdown
exit

interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.168.40.1 255.255.255.0
interface gigabitEthernet 0/0.40
 encapsulation dot1Q 40
 ip address 192.168.50.1 255.255.255.0
exit

! Configure Inter-Router Link
interface gigabitEthernet 0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
exit

! Configure DHCP Pools
ip dhcp excluded-address 192.168.40.1 192.168.40.5
ip dhcp pool VLAN30_POOL
 network 192.168.40.0 255.255.255.0
 default-router 192.168.40.1

ip dhcp excluded-address 192.168.50.1 192.168.50.5
ip dhcp pool VLAN40_POOL
 network 192.168.50.0 255.255.255.0
 default-router 192.168.50.1
exit

! Configure Static Routes to Branch 1
ip route 192.168.10.0 255.255.255.0 10.0.0.1
ip route 192.168.20.0 255.255.255.0 10.0.0.1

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

# Practice Lab 4: 3-Router Ring Topology with OSPF, Multi-VLAN, DHCP, and SSH

## 📌 Overview
This lab demonstrates a redundant three-router enterprise network using **Cisco Packet Tracer**. It connects three branch routers (`Router5`, `Router8`, and `Router6`) in a full-mesh triangle topology running **OSPF Dynamic Routing (Area 0)**, ensuring automatic failover alongside **Inter-VLAN Routing (`802.1Q`)**, multi-pool **DHCP**, and secure remote access via **SSHv2**.

---

## 🛠️ Network Topology & Devices
* **3x Cisco 2911 Routers (`Router5`, `Router8`, `Router6`)**: Interconnected via redundant `/30` links running **OSPF Area 0**, handling `802.1Q` Inter-VLAN routing, DHCP services, and SSHv2 remote management.
* **3x Cisco 2960 Access Switches (`Switch9`, `Switch10`, `Switch11`)**: Segment end-user devices into 6 department VLANs and uplink to their respective routers via `802.1Q` Trunk ports.
* **6x End Devices (`PC18` – `PC23`)**: Dynamically configured via DHCP across six distinct VLAN subnets.

### 🖼️ Topology Diagram
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/99aac95f-6776-43b5-8087-22aabeaed5a7" />

---

## 📊 IP Addressing, VLAN & OSPF Table

### 1. WAN Inter-Router Links (`OSPF Area 0`)

| Link | Router 1 Interface | IP Address | Router 2 Interface | IP Address | Subnet Mask |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`Router5 ↔ Router6`** | `R5 (Gig0/1)` | `10.0.0.1` | `R6 (Gig0/1)` | `10.0.0.2` | `255.255.255.252` |
| **`Router5 ↔ Router8`** | `R5 (Gig0/2)` | `10.0.0.5` | `R8 (Gig0/2)` | `10.0.0.6` | `255.255.255.252` |
| **`Router8 ↔ Router6`** | `R8 (Gig0/1)` | `10.0.0.9` | `R6 (Gig0/2)` | `10.0.0.10` | `255.255.255.252` |

### 2. LAN VLANs & DHCP Pools

| Branch Router | Switch | Host | VLAN ID | Access Port | Sub-Interface | Gateway IP | Subnet Mask | DHCP Pool (Excl `.1`-`.5`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Router5`** | `Switch9` | `PC18` | `VLAN 10` | `Fa0/1` | `Gig0/0.10` | `192.168.10.1` | `255.255.255.0` | `VLAN10_POOL` |
| **`Router5`** | `Switch9` | `PC19` | `VLAN 20` | `Fa0/2` | `Gig0/0.20` | `192.168.20.1` | `255.255.255.0` | `VLAN20_POOL` |
| **`Router8`** | `Switch10` | `PC20` | `VLAN 30` | `Fa0/3` | `Gig0/0.30` | `192.168.30.1` | `255.255.255.0` | `VLAN30_POOL` |
| **`Router8`** | `Switch10` | `PC21` | `VLAN 40` | `Fa0/4` | `Gig0/0.40` | `192.168.40.1` | `255.255.255.0` | `VLAN40_POOL` |
| **`Router6`** | `Switch11` | `PC22` | `VLAN 50` | `Fa0/5` | `Gig0/0.50` | `192.168.50.1` | `255.255.255.0` | `VLAN50_POOL` |
| **`Router6`** | `Switch11` | `PC23` | `VLAN 60` | `Fa0/6` | `Gig0/0.60` | `192.168.60.1` | `255.255.255.0` | `VLAN60_POOL` |

---

## ⚙️ Key Configurations

### 1. Access Switches (`Switch9`, `Switch10`, `Switch11`)
*(Example for `Switch9` - VLAN 10 & 20; repeat with respective VLANs and ports `Fa0/3-4` on `Switch10` and `Fa0/5-6` on `Switch11`)*
```cisco
vlan 10
 name DEPT10
vlan 20
 name DEPT20
exit

interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
exit

interface gigabitEthernet 0/1
 switchport mode trunk
end
write memory
```

### 2. Branch 1 Router (`Router5`) – Sub-Interfaces, DHCP, OSPF & SSH
```cisco
enable
configure terminal
hostname R5-HQ

! LAN Sub-Interfaces
interface gigabitEthernet 0/0
 no shutdown
exit
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
exit

! WAN Interfaces
interface gigabitEthernet 0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
interface gigabitEthernet 0/2
 ip address 10.0.0.5 255.255.255.252
 no shutdown
exit

! DHCP Pools
ip dhcp excluded-address 192.168.10.1 192.168.10.5
ip dhcp pool VLAN10_POOL
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1

ip dhcp excluded-address 192.168.20.1 192.168.20.5
ip dhcp pool VLAN20_POOL
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
exit

! OSPF Dynamic Routing
router ospf 1
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.4 0.0.0.3 area 0
exit

! SSHv2 Configuration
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

### 3. Branch 2 Router (`Router8`) – Sub-Interfaces, DHCP, OSPF & SSH
```cisco
enable
configure terminal
hostname R8-BR1

! LAN Sub-Interfaces
interface gigabitEthernet 0/0
 no shutdown
exit
interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
interface gigabitEthernet 0/0.40
 encapsulation dot1Q 40
 ip address 192.168.40.1 255.255.255.0
exit

! WAN Interfaces
interface gigabitEthernet 0/2
 ip address 10.0.0.6 255.255.255.252
 no shutdown
interface gigabitEthernet 0/1
 ip address 10.0.0.9 255.255.255.252
 no shutdown
exit

! DHCP Pools
ip dhcp excluded-address 192.168.30.1 192.168.30.5
ip dhcp pool VLAN30_POOL
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1

ip dhcp excluded-address 192.168.40.1 192.168.40.5
ip dhcp pool VLAN40_POOL
 network 192.168.40.0 255.255.255.0
 default-router 192.168.40.1
exit

! OSPF Dynamic Routing
router ospf 1
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.40.0 0.0.0.255 area 0
 network 10.0.0.4 0.0.0.3 area 0
 network 10.0.0.8 0.0.0.3 area 0
exit

! SSHv2 Configuration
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

### 4. Branch 3 Router (`Router6`) – Sub-Interfaces, DHCP, OSPF & SSH
```cisco
enable
configure terminal
hostname R6-BR2

! LAN Sub-Interfaces
interface gigabitEthernet 0/0
 no shutdown
exit
interface gigabitEthernet 0/0.50
 encapsulation dot1Q 50
 ip address 192.168.50.1 255.255.255.0
interface gigabitEthernet 0/0.60
 encapsulation dot1Q 60
 ip address 192.168.60.1 255.255.255.0
exit

! WAN Interfaces
interface gigabitEthernet 0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
interface gigabitEthernet 0/2
 ip address 10.0.0.10 255.255.255.252
 no shutdown
exit

! DHCP Pools
ip dhcp excluded-address 192.168.50.1 192.168.50.5
ip dhcp pool VLAN50_POOL
 network 192.168.50.0 255.255.255.0
 default-router 192.168.50.1

ip dhcp excluded-address 192.168.60.1 192.168.60.5
ip dhcp pool VLAN60_POOL
 network 192.168.60.0 255.255.255.0
 default-router 192.168.60.1
exit

! OSPF Dynamic Routing
router ospf 1
 network 192.168.50.0 0.0.0.255 area 0
 network 192.168.60.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.8 0.0.0.3 area 0
exit

! SSHv2 Configuration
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
# Practice Lab 5: Centralized DHCP Server & DHCP Relay Agent (`ip helper-address`) with Multi-VLAN, OSPF, and SSH

## 📌 Overview
This lab demonstrates a centralized IP management architecture in **Cisco Packet Tracer**. Instead of configuring local DHCP pools on every branch router, a dedicated **Centralized DHCP Server (`Server0`)** is deployed in `VLAN 99` at Headquarters (`Router9`). Both `Router9` and `Router10` act as **DHCP Relay Agents (`ip helper-address`)**, forwarding DHCP broadcast requests across `802.1Q` sub-interfaces and **OSPF Area 0** links, alongside **SSHv2** remote management.

---

## 🛠️ Network Topology & Devices
* **2x Cisco 2911 Routers (`Router9` & `Router10`)**: Perform Inter-VLAN routing (`802.1Q`), DHCP Relay (`ip helper-address`), OSPF dynamic routing, and SSHv2 remote management.
* **2x Cisco 2960 Access Switches (`Switch12` & `Switch13`)**: Segment hosts and the centralized server into separate VLANs and uplink via `802.1Q` Trunk links.
* **1x Centralized DHCP Server (`Server0`)**: Hosts four DHCP scopes (`VLAN 10`, `VLAN 20`, `VLAN 30`, `VLAN 40`) in `VLAN 99` (`192.168.99.10`).
* **4x End Devices (`PC24` – `PC27`)**: Dynamically obtain IPv4 configurations across routed VLAN segments via DHCP Relay.

### 🖼️ Topology Diagram
<img width="1917" height="1078" alt="Screenshot 2026-12-30 024009" src="https://github.com/user-attachments/assets/25e5cfbc-fbfc-497c-b9d1-5e25d2f0731c" />
---

## 📊 IP Addressing, VLAN & DHCP Relay Table

| Branch / Link | Host / Device | VLAN ID | Switch Port | Router Interface | Gateway / IP | Subnet Mask | DHCP Role / Scope |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Inter-Router Link** | `R9 ↔ R10` | — | — | `Gig0/1 ↔ Gig0/1` | `10.0.0.1` / `.2` | `255.255.255.252` | OSPF Area 0 |
| **HQ Server (`Router9`)** | `Server0` | `VLAN 99` | `Fa0/3` | `Gig0/0.99` | GW: `192.168.99.1`<br>IP: `192.168.99.10` | `255.255.255.0` | Centralized DHCP Server |
| **HQ LAN 1 (`Router9`)** | `PC24` | `VLAN 10` | `Fa0/1` | `Gig0/0.10` | `192.168.10.1` | `255.255.255.0` | Relay ➔ `192.168.99.10` (`VLAN10`) |
| **HQ LAN 2 (`Router9`)** | `PC25` | `VLAN 20` | `Fa0/2` | `Gig0/0.20` | `192.168.20.1` | `255.255.255.0` | Relay ➔ `192.168.99.10` (`VLAN20`) |
| **Branch LAN 1 (`Router10`)** | `PC26` | `VLAN 30` | `Fa0/1` | `Gig0/0.30` | `192.168.30.1` | `255.255.255.0` | Relay ➔ `192.168.99.10` (`VLAN30`) |
| **Branch LAN 2 (`Router10`)** | `PC27` | `VLAN 40` | `Fa0/2` | `Gig0/0.40` | `192.168.40.1` | `255.255.255.0` | Relay ➔ `192.168.99.10` (`VLAN40`) |

---

## ⚙️ Key Configurations

### 1. Centralized DHCP Server (`Server0`)
* **Static IPv4 Configuration**: IP `192.168.99.10`, Subnet Mask `255.255.255.0`, Default Gateway `192.168.99.1`
* **DHCP Service (`Services > DHCP > On`)**:
  * **Pool `VLAN10`**: Gateway `192.168.10.1`, Start IP `192.168.10.10`, Mask `255.255.255.0`
  * **Pool `VLAN20`**: Gateway `192.168.20.1`, Start IP `192.168.20.10`, Mask `255.255.255.0`
  * **Pool `VLAN30`**: Gateway `192.168.30.1`, Start IP `192.168.30.10`, Mask `255.255.255.0`
  * **Pool `VLAN40`**: Gateway `192.168.40.1`, Start IP `192.168.40.10`, Mask `255.255.255.0`

### 2. HQ Switch (`Switch12`) – VLAN 10, VLAN 20, VLAN 99 & Trunk
```cisco
vlan 10
 name DEPT10
vlan 20
 name DEPT20
vlan 99
 name SERVER_VLAN
exit

interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
interface fa0/3
 switchport mode access
 switchport access vlan 99
exit

interface gigabitEthernet 0/1
 switchport mode trunk
end
write memory
```

### 3. Branch Switch (`Switch13`) – VLAN 30, VLAN 40 & Trunk
```cisco
vlan 30
 name DEPT30
vlan 40
 name DEPT40
exit

interface fa0/1
 switchport mode access
 switchport access vlan 30
interface fa0/2
 switchport mode access
 switchport access vlan 40
exit

interface gigabitEthernet 0/1
 switchport mode trunk
end
write memory
```

### 4. HQ Router (`Router9`) – Sub-Interfaces, DHCP Relay, OSPF & SSH
```cisco
enable
configure terminal
hostname R9-HQ

! Enable Physical LAN Interface
interface gigabitEthernet 0/0
 no shutdown
exit

! Configure 802.1Q Sub-Interfaces with DHCP Relay
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.99.10
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 ip helper-address 192.168.99.10
interface gigabitEthernet 0/0.99
 encapsulation dot1Q 99
 ip address 192.168.99.1 255.255.255.0
exit

! Configure WAN Interface
interface gigabitEthernet 0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
exit

! Configure OSPF Dynamic Routing
router ospf 1
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.99.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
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

### 5. Branch Router (`Router10`) – Sub-Interfaces, DHCP Relay, OSPF & SSH
```cisco
enable
configure terminal
hostname R10-BRANCH

! Enable Physical LAN Interface
interface gigabitEthernet 0/0
 no shutdown
exit

! Configure 802.1Q Sub-Interfaces with DHCP Relay
interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
 ip helper-address 192.168.99.10
interface gigabitEthernet 0/0.40
 encapsulation dot1Q 40
 ip address 192.168.40.1 255.255.255.0
 ip helper-address 192.168.99.10
exit

! Configure WAN Interface
interface gigabitEthernet 0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
exit

! Configure OSPF Dynamic Routing
router ospf 1
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.40.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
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
# Practice Lab 6: Multi-Switch Cascaded Trunking with Native VLAN 99, Allowed VLANs, DHCP, and SSH

## 📌 Overview
This lab demonstrates an enterprise multi-switch cascaded network in **Cisco Packet Tracer**. Three access switches (`Switch14`, `Switch15`, and `Switch16`) are daisy-chained via **802.1Q Trunk links** configured with **Native VLAN 99** and explicit **Allowed VLAN lists** for enhanced Layer 2 security, paired with **Router-on-a-Stick (`Router11`)**, multi-pool **DHCP**, and **SSHv2** remote management.

---

## 🛠️ Network Topology & Devices
* **1x Cisco 2911 Core Router (`Router11`)**: Performs Inter-VLAN routing (`802.1Q`) across 6 VLANs, hosts 6 DHCP pools, and enables SSHv2 remote access.
* **3x Cisco 2960 Switches (`Switch14`, `Switch15`, `Switch16`)**: Cascaded in series via `802.1Q` Trunk links with Native VLAN 99 and restricted VLAN traffic (`10,20,30,40,50,60,99`).
* **6x End Devices (`PC28` – `PC33`)**: Segmented across 6 department VLANs and dynamically configured via DHCP.

### 🖼️ Topology Diagram
<img width="1917" height="1078" alt="Screenshot 2026-12-30 025414" src="https://github.com/user-attachments/assets/e4b81cc9-9357-4e1a-ab1b-5744eea48df2" />

---

## 📊 IP Addressing, VLAN & Trunk Security Table

| Department / Role | Host | VLAN ID | Switch & Port | Router Sub-Interface | Gateway IP | Subnet Mask | DHCP Pool (Excl `.1`-`.5`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **DEPT 10** | `PC28` | `VLAN 10` | `Switch14 (Fa0/1)` | `Gig0/0.10` | `192.168.10.1` | `255.255.255.0` | `VLAN10_POOL` |
| **DEPT 20** | `PC29` | `VLAN 20` | `Switch14 (Fa0/2)` | `Gig0/0.20` | `192.168.20.1` | `255.255.255.0` | `VLAN20_POOL` |
| **DEPT 30** | `PC30` | `VLAN 30` | `Switch15 (Fa0/1)` | `Gig0/0.30` | `192.168.30.1` | `255.255.255.0` | `VLAN30_POOL` |
| **DEPT 40** | `PC31` | `VLAN 40` | `Switch15 (Fa0/2)` | `Gig0/0.40` | `192.168.40.1` | `255.255.255.0` | `VLAN40_POOL` |
| **DEPT 50** | `PC32` | `VLAN 50` | `Switch16 (Fa0/1)` | `Gig0/0.50` | `192.168.50.1` | `255.255.255.0` | `VLAN50_POOL` |
| **DEPT 60** | `PC33` | `VLAN 60` | `Switch16 (Fa0/2)` | `Gig0/0.60` | `192.168.60.1` | `255.255.255.0` | `VLAN60_POOL` |
| **Native VLAN** | — | `VLAN 99` | All Trunk Links | — | — | — | Untagged Trunk Security |

---

## ⚙️ Key Configurations

### 1. Root Switch (`Switch14`) – VLANs, Access Ports & Dual Trunks
```cisco
vlan 10,20,30,40,50,60,99
exit

interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
exit

interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,40,50,60,99
end
write memory
```

### 2. Middle Switch (`Switch15`) – VLANs, Access Ports & Dual Trunks
```cisco
vlan 10,20,30,40,50,60,99
exit

interface fa0/1
 switchport mode access
 switchport access vlan 30
interface fa0/2
 switchport mode access
 switchport access vlan 40
exit

interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,40,50,60,99
end
write memory
```

### 3. Edge Switch (`Switch16`) – VLANs, Access Ports & Uplink Trunk
```cisco
vlan 10,20,30,40,50,60,99
exit

interface fa0/1
 switchport mode access
 switchport access vlan 50
interface fa0/2
 switchport mode access
 switchport access vlan 60
exit

interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,40,50,60,99
end
write memory
```

### 4. Core Router (`Router11`) – Sub-Interfaces, DHCP & SSHv2
```cisco
enable
configure terminal
hostname R11-CORE

! Enable Physical LAN Interface
interface gigabitEthernet 0/0
 no shutdown
exit

! Configure 802.1Q Sub-Interfaces (VLAN 10 - 60)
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

ip dhcp excluded-address 192.168.50.1 192.168.50.5
ip dhcp pool VLAN50_POOL
 network 192.168.50.0 255.255.255.0
 default-router 192.168.50.1

ip dhcp excluded-address 192.168.60.1 192.168.60.5
ip dhcp pool VLAN60_POOL
 network 192.168.60.0 255.255.255.0
 default-router 192.168.60.1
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
# Practice Lab 7: Hub-and-Spoke Enterprise Network (4 Routers) with OSPF, Multi-VLAN, DHCP, and SSH

## 📌 Overview
This lab demonstrates a scalable **Hub-and-Spoke** enterprise network architecture using **Cisco Packet Tracer**. A central Headquarters router (`Router0`) interconnects three remote branch offices (`Router1`, `Router2`, and `Router3`) using both GigabitEthernet Cross-Over links and a **Serial WAN link (`HWIC-2T`)**. All four routers run **OSPF Dynamic Routing (Area 0)**, **802.1Q Inter-VLAN Routing**, multi-pool **DHCP**, and secure remote administration via **SSHv2**.

---

## 🛠️ Network Topology & Devices
* **1x Hub Core Router (`Router0` - Cisco 2911 + `HWIC-2T`)**: Acts as the central network hub connecting all three branch routers, handling `VLAN 10` & `VLAN 20`, DHCP pools, OSPF Area 0, and SSHv2.
* **3x Spoke Branch Routers (`Router1`, `Router2`, `Router3` - Cisco 2911)**: Remote branch gateways (`Router3` equipped with `HWIC-2T` for Serial WAN connectivity), each managing two department VLANs, local DHCP pools, OSPF Area 0, and SSHv2.
* **4x Cisco 2960 Access Switches (`Switch0` – `Switch3`)**: Segment branch hosts into eight distinct VLANs and uplink to their respective routers via `802.1Q` Trunk links.
* **8x End Devices (`PC0` – `PC7`)**: Dynamically obtain IPv4 configurations across eight routed VLAN subnets via DHCP.

### 🖼️ Topology Diagram
<img width="1917" height="1078" alt="Screenshot 2026-12-30 064645" src="https://github.com/user-attachments/assets/d5e03755-2d26-42d6-8225-0638f133cb34" />

---

## 📊 IP Addressing, VLAN & OSPF Table

### 1. WAN Inter-Router Links (`OSPF Area 0`)

| Link | Hub Interface (`Router0`) | Hub IP | Spoke Interface | Spoke IP | Subnet Mask | Link Type |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Router0 ↔ Router1`** | `Gig0/1` | `10.0.0.1` | `R1 (Gig0/1)` | `10.0.0.2` | `255.255.255.252` | Ethernet Cross-Over |
| **`Router0 ↔ Router2`** | `Gig0/2` | `10.0.0.5` | `R2 (Gig0/1)` | `10.0.0.6` | `255.255.255.252` | Ethernet Cross-Over |
| **`Router0 ↔ Router3`** | `Serial0/3/0` | `10.0.0.9` | `R3 (Serial0/3/0)` | `10.0.0.10` | `255.255.255.252` | Serial WAN (`HWIC-2T`) |

### 2. LAN VLANs & DHCP Pools

| Branch Router | Switch | Host | VLAN ID | Access Port | Sub-Interface | Gateway IP | Subnet Mask | DHCP Pool (Excl `.1`-`.5`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Router0` (HQ)** | `Switch0` | `PC0` | `VLAN 10` | `Fa0/1` | `Gig0/0.10` | `192.168.10.1` | `255.255.255.0` | `VLAN10_POOL` |
| **`Router0` (HQ)** | `Switch0` | `PC1` | `VLAN 20` | `Fa0/2` | `Gig0/0.20` | `192.168.20.1` | `255.255.255.0` | `VLAN20_POOL` |
| **`Router1` (BR1)** | `Switch1` | `PC2` | `VLAN 30` | `Fa0/1` | `Gig0/0.30` | `192.168.30.1` | `255.255.255.0` | `VLAN30_POOL` |
| **`Router1` (BR1)** | `Switch1` | `PC3` | `VLAN 40` | `Fa0/2` | `Gig0/0.40` | `192.168.40.1` | `255.255.255.0` | `VLAN40_POOL` |
| **`Router2` (BR2)** | `Switch2` | `PC4` | `VLAN 50` | `Fa0/1` | `Gig0/0.50` | `192.168.50.1` | `255.255.255.0` | `VLAN50_POOL` |
| **`Router2` (BR2)** | `Switch2` | `PC5` | `VLAN 60` | `Fa0/2` | `Gig0/0.60` | `192.168.60.1` | `255.255.255.0` | `VLAN60_POOL` |
| **`Router3` (BR3)** | `Switch3` | `PC6` | `VLAN 70` | `Fa0/1` | `Gig0/0.70` | `192.168.70.1` | `255.255.255.0` | `VLAN70_POOL` |
| **`Router3` (BR3)** | `Switch3` | `PC7` | `VLAN 80` | `Fa0/2` | `Gig0/0.80` | `192.168.80.1` | `255.255.255.0` | `VLAN80_POOL` |

---

## ⚙️ Key Configurations

### 1. Access Switches (`Switch0` – `Switch3`)
*(Example for `Switch0` - VLAN 10 & 20; repeat with respective VLANs `30/40`, `50/60`, and `70/80` on `Switch1`–`Switch3`)*
```cisco
vlan 10
 name DEPT10
vlan 20
 name DEPT20
exit

interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
exit

interface gigabitEthernet 0/1
 switchport mode trunk
end
write memory
```

### 2. Hub Core Router (`Router0`) – Sub-Interfaces, WAN Links, DHCP, OSPF & SSH
```cisco
enable
configure terminal
hostname R0-HUB

! LAN Sub-Interfaces
interface gigabitEthernet 0/0
 no shutdown
exit
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
exit

! WAN Links to Spokes
interface gigabitEthernet 0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
interface gigabitEthernet 0/2
 ip address 10.0.0.5 255.255.255.252
 no shutdown
interface serial 0/3/0
 ip address 10.0.0.9 255.255.255.252
 clock rate 64000
 no shutdown
exit

! DHCP Pools
ip dhcp excluded-address 192.168.10.1 192.168.10.5
ip dhcp pool VLAN10_POOL
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1

ip dhcp excluded-address 192.168.20.1 192.168.20.5
ip dhcp pool VLAN20_POOL
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
exit

! OSPF Dynamic Routing
router ospf 1
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.4 0.0.0.3 area 0
 network 10.0.0.8 0.0.0.3 area 0
exit

! SSHv2 Configuration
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

### 3. Spoke Branch 1 (`Router1`) – Sub-Interfaces, DHCP, OSPF & SSH
```cisco
enable
configure terminal
hostname R1-BR1

interface gigabitEthernet 0/0
 no shutdown
exit
interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
interface gigabitEthernet 0/0.40
 encapsulation dot1Q 40
 ip address 192.168.40.1 255.255.255.0
exit

interface gigabitEthernet 0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
exit

ip dhcp excluded-address 192.168.30.1 192.168.30.5
ip dhcp pool VLAN30_POOL
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1

ip dhcp excluded-address 192.168.40.1 192.168.40.5
ip dhcp pool VLAN40_POOL
 network 192.168.40.0 255.255.255.0
 default-router 192.168.40.1
exit

router ospf 1
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.40.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
exit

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

### 4. Spoke Branch 2 (`Router2`) – Sub-Interfaces, DHCP, OSPF & SSH
```cisco
enable
configure terminal
hostname R2-BR2

interface gigabitEthernet 0/0
 no shutdown
exit
interface gigabitEthernet 0/0.50
 encapsulation dot1Q 50
 ip address 192.168.50.1 255.255.255.0
interface gigabitEthernet 0/0.60
 encapsulation dot1Q 60
 ip address 192.168.60.1 255.255.255.0
exit

interface gigabitEthernet 0/1
 ip address 10.0.0.6 255.255.255.252
 no shutdown
exit

ip dhcp excluded-address 192.168.50.1 192.168.50.5
ip dhcp pool VLAN50_POOL
 network 192.168.50.0 255.255.255.0
 default-router 192.168.50.1

ip dhcp excluded-address 192.168.60.1 192.168.60.5
ip dhcp pool VLAN60_POOL
 network 192.168.60.0 255.255.255.0
 default-router 192.168.60.1
exit

router ospf 1
 network 192.168.50.0 0.0.0.255 area 0
 network 192.168.60.0 0.0.0.255 area 0
 network 10.0.0.4 0.0.0.3 area 0
exit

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

### 5. Spoke Branch 3 (`Router3`) – Sub-Interfaces, Serial WAN, DHCP, OSPF & SSH
```cisco
enable
configure terminal
hostname R3-BR3

interface gigabitEthernet 0/0
 no shutdown
exit
interface gigabitEthernet 0/0.70
 encapsulation dot1Q 70
 ip address 192.168.70.1 255.255.255.0
interface gigabitEthernet 0/0.80
 encapsulation dot1Q 80
 ip address 192.168.80.1 255.255.255.0
exit

interface serial 0/3/0
 ip address 10.0.0.10 255.255.255.252
 no shutdown
exit

ip dhcp excluded-address 192.168.70.1 192.168.70.5
ip dhcp pool VLAN70_POOL
 network 192.168.70.0 255.255.255.0
 default-router 192.168.70.1

ip dhcp excluded-address 192.168.80.1 192.168.80.5
ip dhcp pool VLAN80_POOL
 network 192.168.80.0 255.255.255.0
 default-router 192.168.80.1
exit

router ospf 1
 network 192.168.70.0 0.0.0.255 area 0
 network 192.168.80.0 0.0.0.255 area 0
 network 10.0.0.8 0.0.0.3 area 0
exit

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
# Practice Lab 8: VLAN Security & ACL Filtering with OSPF, DHCP, and Restricted SSH

## 📌 Overview
This lab demonstrates enterprise network segmentation and Layer 3 security policies using **Cisco Packet Tracer**. It connects a Headquarters router (`Router0` - Cisco 2911) and a Branch router (`Router1` - Cisco ISR4321) running **OSPF Dynamic Routing (Area 0)**, **802.1Q Inter-VLAN Routing**, and multi-pool **DHCP**. Security is enforced using **Extended Access Control Lists (ACLs)** to isolate Guest traffic from sensitive HR/Finance subnets and **Standard ACLs (`access-class`)** to restrict **SSHv2** remote management exclusively to the IT department.

---

## 🛠️ Network Topology & Devices
* **1x Headquarters Core Router (`Router0` - Cisco 2911)**: Performs `802.1Q` Inter-VLAN routing (`VLAN 10, 20, 30`), multi-pool DHCP, OSPF Area 0, Extended ACL traffic filtering, and restricted SSHv2.
* **1x Branch Router (`Router1` - Cisco ISR4321)**: Manages `VLAN 40 (FINANCE)` via `Gig0/0/0.40`, DHCP pool, OSPF Area 0, and SSHv2.
* **2x Cisco 2960 Access Switches (`Switch0` & `Switch1`)**: Segment hosts into department VLANs and uplink to their respective routers via `802.1Q` Trunk links.
* **4x End Devices (`PC0` – `PC3`)**: Dynamically configured via DHCP across four isolated VLAN subnets.

### 🖼️ Topology Diagram
<img width="1917" height="1078" alt="Screenshot 2026-12-30 070108" src="https://github.com/user-attachments/assets/04cfb45d-1233-42cb-8e5a-62165e40c81a" />

---

## 📊 IP Addressing, VLAN & Security Policy Table

| Branch / Link | Host | Department | VLAN ID | Switch Port | Router Interface | Gateway / IP | Subnet Mask | Security / ACL Policy |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Inter-Router Link** | `R0 ↔ R1` | WAN Link | — | — | `Gig0/1 ↔ Gig0/0/1` | `10.0.0.1` / `.2` | `255.255.255.252` | OSPF Area 0 |
| **HQ (`Router0`)** | `PC0` | **IT** | `VLAN 10` | `Fa0/1` | `Gig0/0.10` | `192.168.10.1` | `255.255.255.0` | Full access + Permitted for SSH |
| **HQ (`Router0`)** | `PC1` | **HR** | `VLAN 20` | `Fa0/2` | `Gig0/0.20` | `192.168.20.1` | `255.255.255.0` | Full LAN/WAN access (SSH Denied) |
| **HQ (`Router0`)** | `PC2` | **GUEST** | `VLAN 30` | `Fa0/3` | `Gig0/0.30` | `192.168.30.1` | `255.255.255.0` | Blocked from HR (`.20.0`) & Finance (`.40.0`) |
| **Branch (`Router1`)** | `PC3` | **FINANCE** | `VLAN 40` | `Fa0/1` | `Gig0/0/0.40` | `192.168.40.1` | `255.255.255.0` | Isolated from Guest VLAN 30 |

---

## ⚙️ Key Configurations

### 1. HQ Switch (`Switch0`) – VLAN 10, 20, 30 & Trunk
```cisco
vlan 10
 name IT
vlan 20
 name HR
vlan 30
 name GUEST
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
exit

interface gigabitEthernet 0/1
 switchport mode trunk
end
write memory
```

### 2. Branch Switch (`Switch1`) – VLAN 40 & Trunk
```cisco
vlan 40
 name FINANCE
exit

interface fa0/1
 switchport mode access
 switchport access vlan 40
exit

interface gigabitEthernet 0/1
 switchport mode trunk
end
write memory
```

### 3. HQ Router (`Router0` - 2911) – Sub-Interfaces, DHCP, OSPF, ACLs & Restricted SSH
```cisco
enable
configure terminal
hostname R0-HQ

! Enable Physical LAN Interface & Configure Sub-Interfaces
interface gigabitEthernet 0/0
 no shutdown
exit

interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
exit

! Configure Inter-Router Link
interface gigabitEthernet 0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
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
exit

! Configure OSPF Dynamic Routing
router ospf 1
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
exit

! Configure Extended ACL to Isolate Guest VLAN 30
ip access-list extended GUEST_FILTER
 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.40.0 0.0.0.255
 permit ip any any
exit

interface gigabitEthernet 0/0.30
 ip access-group GUEST_FILTER in
exit

! Configure SSHv2 Restricted Only to IT Subnet (VLAN 10)
enable secret Admin@2026
ip domain-name zonkhmer.org
username admin secret Ssh@2026
crypto key generate rsa
! Modulus: 1024
ip ssh version 2

access-list 10 permit 192.168.10.0 0.0.0.255
line vty 0 4
 access-class 10 in
 transport input ssh
 login local
end
write memory
```

### 4. Branch Router (`Router1` - ISR4321) – Sub-Interface, DHCP, OSPF & SSH
```cisco
enable
configure terminal
hostname R1-BRANCH

! Enable Physical LAN Interface & Configure Sub-Interface
interface gigabitEthernet 0/0/0
 no shutdown
exit

interface gigabitEthernet 0/0/0.40
 encapsulation dot1Q 40
 ip address 192.168.40.1 255.255.255.0
exit

! Configure Inter-Router Link
interface gigabitEthernet 0/0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
exit

! Configure DHCP Pool
ip dhcp excluded-address 192.168.40.1 192.168.40.5
ip dhcp pool VLAN40_POOL
 network 192.168.40.0 255.255.255.0
 default-router 192.168.40.1
exit

! Configure OSPF Dynamic Routing
router ospf 1
 network 192.168.40.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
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
# Practice Lab 9: Large-Scale Multi-Branch Enterprise Network (4 Routers, 5 Switches, 15 VLANs, OSPF, DHCP & SSH)

## 📌 Overview
This lab demonstrates a full-scale enterprise network infrastructure built in **Cisco Packet Tracer**. A central Headquarters router (`Router0`) connects three remote branch offices (`Router1`, `Router2`, and `Router3`) via Ethernet Cross-Over and Serial WAN links running **OSPF Dynamic Routing (Area 0)**. Across **5 access/distribution switches**, **11 client workstations**, and **5 dedicated servers**, the network implements **15 isolated VLANs (`VLAN 10` – `VLAN 150`)**, **802.1Q Inter-VLAN Routing**, multi-pool **DHCP**, and **SSHv2** remote administration.

---

## 🛠️ Network Topology & Devices
* **1x Hub Core Router (`Router0` - Cisco 2911 + `HWIC-2T`)**: Central network hub managing `VLAN 10`–`40`, DHCP pools, OSPF Area 0, and SSHv2.
* **3x Branch Routers (`Router1`, `Router2`, `Router3` - Cisco 2911)**: Remote branch routers (`Router3` equipped with `HWIC-2T` for Serial WAN connectivity) managing `VLAN 50`–`150`, DHCP pools, OSPF Area 0, and SSHv2.
* **5x Cisco 2960 Switches (`Switch0` – `Switch4`)**: Segment workstations and servers into 15 department/server VLANs, including cascaded inter-switch Trunk links (`Switch1 ↔ Switch2` and `Switch3 ↔ Switch4`).
* **11x Client Workstations (`PC0` – `PC10`)**: Dynamically configured via DHCP across 11 user VLANs.
* **5x Enterprise Servers (`Server1` – `Server5`)**: Deployed with static IPv4 addresses across dedicated server VLANs (`VLAN 120`–`150`).

### 🖼️ Topology Diagram
<img width="1917" height="1078" alt="Screenshot 2026-12-30 073446" src="https://github.com/user-attachments/assets/3fdd9fde-d45d-4368-a921-fea20f452fb7" />

---

## 📊 IP Addressing, VLAN & OSPF Table

### 1. WAN Inter-Router Links (`OSPF Area 0`)

| Link | Hub Interface (`Router0`) | Hub IP | Branch Interface | Branch IP | Subnet Mask | Link Type |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Router0 ↔ Router1`** | `Gig0/1` | `10.0.0.1` | `R1 (Gig0/1)` | `10.0.0.2` | `255.255.255.252` | Ethernet Cross-Over |
| **`Router0 ↔ Router2`** | `Gig0/2` | `10.0.0.5` | `R2 (Gig0/1)` | `10.0.0.6` | `255.255.255.252` | Ethernet Cross-Over |
| **`Router0 ↔ Router3`** | `Serial0/3/0` | `10.0.0.9` | `R3 (Serial0/3/0)` | `10.0.0.10` | `255.255.255.252` | Serial WAN (`HWIC-2T`) |

### 2. LAN VLANs, DHCP Pools & Static Servers

| Router | Switch & Port | Host / Server | VLAN ID | Sub-Interface | Gateway IP | Host / Server IP | Addressing |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Router0`** | `Switch0 (Fa0/1)` | `PC0` | `VLAN 10` | `Gig0/0.10` | `192.168.10.1` | Dynamic | `VLAN10_POOL` |
| **`Router0`** | `Switch0 (Fa0/2)` | `PC1` | `VLAN 20` | `Gig0/0.20` | `192.168.20.1` | Dynamic | `VLAN20_POOL` |
| **`Router0`** | `Switch0 (Fa0/3)` | `PC2` | `VLAN 30` | `Gig0/0.30` | `192.168.30.1` | Dynamic | `VLAN30_POOL` |
| **`Router0`** | `Switch0 (Fa0/4)` | `PC3` | `VLAN 40` | `Gig0/0.40` | `192.168.40.1` | Dynamic | `VLAN40_POOL` |
| **`Router1`** | `Switch1 (Fa0/1)` | `PC10` | `VLAN 50` | `Gig0/0.50` | `192.168.50.1` | Dynamic | `VLAN50_POOL` |
| **`Router1`** | `Switch1 (Fa0/2)` | `Server1` | `VLAN 120` | `Gig0/0.120` | `192.168.120.1` | `192.168.120.10` | Static (DNS) |
| **`Router1`** | `Switch2 (Fa0/1)` | `PC4` | `VLAN 60` | `Gig0/0.60` | `192.168.60.1` | Dynamic | `VLAN60_POOL` |
| **`Router1`** | `Switch2 (Fa0/2)` | `PC5` | `VLAN 70` | `Gig0/0.70` | `192.168.70.1` | Dynamic | `VLAN70_POOL` |
| **`Router1`** | `Switch2 (Fa0/3)` | `PC6` | `VLAN 80` | `Gig0/0.80` | `192.168.80.1` | Dynamic | `VLAN80_POOL` |
| **`Router1`** | `Switch2 (Fa0/4)` | `PC7` | `VLAN 90` | `Gig0/0.90` | `192.168.90.1` | Dynamic | `VLAN90_POOL` |
| **`Router2`** | `Switch3 (Fa0/1)` | `PC8` | `VLAN 100` | `Gig0/0.100` | `192.168.100.1` | Dynamic | `VLAN100_POOL` |
| **`Router2`** | `Switch3 (Fa0/2-3)` | `Server2`, `Server3` | `VLAN 130` | `Gig0/0.130` | `192.168.130.1` | `.130.10`, `.130.20` | Static (Web) |
| **`Router2`** | `Switch4 (Fa0/1)` | `PC9` | `VLAN 110` | `Gig0/0.110` | `192.168.110.1` | Dynamic | `VLAN110_POOL` |
| **`Router2`** | `Switch4 (Fa0/2)` | `Server4` | `VLAN 140` | `Gig0/0.140` | `192.168.140.1` | `192.168.140.10` | Static (App) |
| **`Router3`** | `Switch4 (Fa0/3)` | `Server5` | `VLAN 150` | `Gig0/0.150` | `192.168.150.1` | `192.168.150.10` | Static (Backup) |

---

## ⚙️ Key Configurations

### 1. Switches (`Switch0` – `Switch4`) – VLANs, Access Ports & Trunks
```cisco
! Example: Switch1 (Cascaded to Switch2 via Gig0/2 and Uplinked to Router1 via Gig0/1)
vlan 50,60,70,80,90,120
exit

interface fa0/1
 switchport mode access
 switchport access vlan 50
interface fa0/2
 switchport mode access
 switchport access vlan 120
exit

interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
end
write memory
```
*(Repeat corresponding VLAN creation, Access port assignments, and `switchport mode trunk` uplinks across `Switch0`, `Switch2`, `Switch3`, and `Switch4`.)*

### 2. Hub Core Router (`Router0`) – Sub-Interfaces, WAN Links, DHCP, OSPF & SSH
```cisco
enable
configure terminal
hostname R0-HUB

! LAN Sub-Interfaces (VLAN 10 - 40)
interface gigabitEthernet 0/0
 no shutdown
exit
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

! WAN Inter-Router Links
interface gigabitEthernet 0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
interface gigabitEthernet 0/2
 ip address 10.0.0.5 255.255.255.252
 no shutdown
interface serial 0/3/0
 ip address 10.0.0.9 255.255.255.252
 clock rate 64000
 no shutdown
exit

! DHCP Pools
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

! OSPF Dynamic Routing
router ospf 1
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.40.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.4 0.0.0.3 area 0
 network 10.0.0.8 0.0.0.3 area 0
exit

! SSHv2 Configuration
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

### 3. Branch Routers (`Router1`, `Router2`, `Router3`) – Sub-Interfaces, DHCP, OSPF & SSH
```cisco
! Example: Router1 (Manages VLAN 50, 60, 70, 80, 90, 120)
enable
configure terminal
hostname R1-BRANCH1

interface gigabitEthernet 0/0
 no shutdown
exit
interface gigabitEthernet 0/0.50
 encapsulation dot1Q 50
 ip address 192.168.50.1 255.255.255.0
interface gigabitEthernet 0/0.60
 encapsulation dot1Q 60
 ip address 192.168.60.1 255.255.255.0
interface gigabitEthernet 0/0.70
 encapsulation dot1Q 70
 ip address 192.168.70.1 255.255.255.0
interface gigabitEthernet 0/0.80
 encapsulation dot1Q 80
 ip address 192.168.80.1 255.255.255.0
interface gigabitEthernet 0/0.90
 encapsulation dot1Q 90
 ip address 192.168.90.1 255.255.255.0
interface gigabitEthernet 0/0.120
 encapsulation dot1Q 120
 ip address 192.168.120.1 255.255.255.0
exit

interface gigabitEthernet 0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
exit

! Configure DHCP Pools for VLAN 50, 60, 70, 80, 90 (and VLAN 100/110 on Router2)
! Enable OSPF Area 0 for all connected VLAN subnets and WAN links
! Enable SSHv2 (ip domain-name, username, crypto key generate rsa 1024, line vty 0 4)
end
write memory
```
# Practice Lab 10: Ultimate Multi-Site Enterprise Capstone Network (5 Routers, 6 Switches, 13 VLANs, OSPF, DHCP Relay, ACL & SSH)

## 📌 Overview
This capstone lab represents the culmination of a 10-part enterprise networking series built in **Cisco Packet Tracer**. It integrates **5 Cisco 2911 Routers** interconnected via Ethernet Cross-Over and Serial WAN (`HWIC-2T`) links running **OSPF Dynamic Routing (Area 0)**. Across **6 switches**, **12 client workstations**, and **3 enterprise servers** (`DHCP`, `DNS`, and `Web`), the architecture implements **13 isolated VLANs (`VLAN 10` – `VLAN 120` & `VLAN 99`)**, **802.1Q Inter-VLAN Routing**, **Centralized DHCP Relay (`ip helper-address`)**, **Extended ACL traffic filtering**, and **Restricted SSHv2** remote management.

---

## 🛠️ Network Topology & Devices
* **5x Cisco 2911 Enterprise Routers (`Router0` – `Router4`)**: Interconnected in series via `/30` Ethernet and Serial WAN (`HWIC-2T`) links running **OSPF Area 0**, handling `802.1Q` Inter-VLAN routing, DHCP Relay (`ip helper-address`), ACL security policies, and restricted SSHv2.
* **6x Cisco 2960 Switches (`Switch0` – `Switch5`)**: Segment workstations and servers into 13 VLANs, including an inter-switch Trunk link (`Switch1 ↔ Switch2`).
* **3x Enterprise Servers (`Server0` – `Server2` in `VLAN 99`)**:
  * `Server0` (`192.168.99.10`): Centralized DHCP Server hosting 12 VLAN scopes.
  * `Server1` (`192.168.99.20`): Enterprise DNS Server (`zonkhmer.org`).
  * `Server2` (`192.168.99.30`): Enterprise HTTP Web Server.
* **12x Client Workstations (`PC0` – `PC11`)**: Dynamically configured via Centralized DHCP Relay across 12 department VLANs.

### 🖼️ Topology Diagram
<img width="1917" height="1078" alt="Screenshot 2026-12-30 081716" src="https://github.com/user-attachments/assets/40408e15-5fcd-4268-9f81-20dbb157c671" />

---

## 📊 IP Addressing, VLAN & OSPF Table

### 1. WAN Inter-Router Links (`OSPF Area 0`)

| Link | Router A Interface | IP Address | Router B Interface | IP Address | Subnet Mask | Link Type |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`Router0 ↔ Router1`** | `R0 (Gig0/1)` | `10.0.0.1` | `R1 (Gig0/1)` | `10.0.0.2` | `255.255.255.252` | Ethernet Cross-Over |
| **`Router1 ↔ Router2`** | `R1 (Gig0/2)` | `10.0.0.5` | `R2 (Gig0/1)` | `10.0.0.6` | `255.255.255.252` | Ethernet Cross-Over |
| **`Router2 ↔ Router3`** | `R2 (Serial0/3/0)` | `10.0.0.9` | `R3 (Serial0/3/0)` | `10.0.0.10` | `255.255.255.252` | Serial WAN (`HWIC-2T`) |
| **`Router3 ↔ Router4`** | `R3 (Serial0/3/1)` | `10.0.0.13` | `R4 (Serial0/3/0)` | `10.0.0.14` | `255.255.255.252` | Serial WAN (`HWIC-2T`) |

### 2. LAN VLANs, Servers & DHCP Relay Scopes

| Router | Switch & Port | Host / Server | VLAN ID | Sub-Interface | Gateway IP (`/24`) | Host / Server IP | Role / Security Policy |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`Router0`** | `Switch0 (Fa0/1)` | `PC0` (IT) | `VLAN 10` | `Gig0/0.10` | `192.168.10.1` | Dynamic (Relay) | Full Access + SSH Permitted |
| **`Router0`** | `Switch0 (Fa0/2)` | `PC1` (HR) | `VLAN 20` | `Gig0/0.20` | `192.168.20.1` | Dynamic (Relay) | LAN/WAN Access (SSH Denied) |
| **`Router0`** | `Switch0 (Fa0/3)` | `PC2` (GUEST) | `VLAN 30` | `Gig0/0.30` | `192.168.30.1` | Dynamic (Relay) | Blocked from HR & Servers (ACL) |
| **`Router0`** | `Switch0 (Fa0/4)` | `PC3` (SALE) | `VLAN 40` | `Gig0/0.40` | `192.168.40.1` | Dynamic (Relay) | Standard Departmental Access |
| **`Router1`** | `Switch1 (Fa0/1-3)` | `Server0`–`Server2` | `VLAN 99` | `Gig0/0.99` | `192.168.99.1` | `.99.10`, `.20`, `.30` | DHCP, DNS & Web Servers |
| **`Router1`** | `Switch2 (Fa0/1)` | `PC4` | `VLAN 50` | `Gig0/0.50` | `192.168.50.1` | Dynamic (Relay) | DHCP Relay ➔ `192.168.99.10` |
| **`Router1`** | `Switch2 (Fa0/2)` | `PC5` | `VLAN 60` | `Gig0/0.60` | `192.168.60.1` | Dynamic (Relay) | DHCP Relay ➔ `192.168.99.10` |
| **`Router2`** | `Switch3 (Fa0/1)` | `PC6` | `VLAN 70` | `Gig0/0.70` | `192.168.70.1` | Dynamic (Relay) | DHCP Relay ➔ `192.168.99.10` |
| **`Router2`** | `Switch3 (Fa0/2)` | `PC7` | `VLAN 80` | `Gig0/0.80` | `192.168.80.1` | Dynamic (Relay) | DHCP Relay ➔ `192.168.99.10` |
| **`Router3`** | `Switch4 (Fa0/1)` | `PC8` | `VLAN 90` | `Gig0/0.90` | `192.168.90.1` | Dynamic (Relay) | DHCP Relay ➔ `192.168.99.10` |
| **`Router3`** | `Switch4 (Fa0/2)` | `PC9` | `VLAN 100` | `Gig0/0.100` | `192.168.100.1` | Dynamic (Relay) | DHCP Relay ➔ `192.168.99.10` |
| **`Router4`** | `Switch5 (Fa0/1)` | `PC10` | `VLAN 110` | `Gig0/0.110` | `192.168.110.1` | Dynamic (Relay) | DHCP Relay ➔ `192.168.99.10` |
| **`Router4`** | `Switch5 (Fa0/2)` | `PC11` | `VLAN 120` | `Gig0/0.120` | `192.168.120.1` | Dynamic (Relay) | DHCP Relay ➔ `192.168.99.10` |

---

## ⚙️ Key Configurations

### 1. Enterprise Servers (`VLAN 99` – `Switch1`)
* **`Server0` (`DHCP`)**: Static IP `192.168.99.10` /24, GW `192.168.99.1` — Configured with 12 DHCP scopes (`VLAN 10`–`80` & `90`–`120`), Start IP `.10`, DNS Server `192.168.99.20`.
* **`Server1` (`DNS`)**: Static IP `192.168.99.20` /24, GW `192.168.99.1` — DNS `A` Record: `zonkhmer.org` ➔ `192.168.99.30`.
* **`Server2` (`WEB`)**: Static IP `192.168.99.30` /24, GW `192.168.99.1` — HTTP Service enabled.

### 2. Core Router (`Router0`) – Sub-Interfaces, DHCP Relay, OSPF, ACL & Restricted SSH
```cisco
enable
configure terminal
hostname R0-HQ

! LAN Sub-Interfaces with DHCP Relay
interface gigabitEthernet 0/0
 no shutdown
exit
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.99.10
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 ip helper-address 192.168.99.10
interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
 ip helper-address 192.168.99.10
interface gigabitEthernet 0/0.40
 encapsulation dot1Q 40
 ip address 192.168.40.1 255.255.255.0
 ip helper-address 192.168.99.10
exit

! WAN Interface
interface gigabitEthernet 0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
exit

! OSPF Dynamic Routing
router ospf 1
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
 network 192.168.40.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
exit

! Extended ACL to Isolate Guest VLAN 30 from HR & Servers
ip access-list extended GUEST_FILTER
 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.99.0 0.0.0.255
 permit ip any any
exit
interface gigabitEthernet 0/0.30
 ip access-group GUEST_FILTER in
exit

! SSHv2 Restricted Only to IT Subnet (VLAN 10)
enable secret Admin@2026
ip domain-name zonkhmer.org
username admin secret Ssh@2026
crypto key generate rsa
! Modulus: 1024
ip ssh version 2

access-list 10 permit 192.168.10.0 0.0.0.255
line vty 0 4
 access-class 10 in
 transport input ssh
 login local
end
write memory
```

### 3. Server & Branch Routers (`Router1` – `Router4`) – Relay, OSPF & Restricted SSH
```cisco
! Example: Router1 (Manages VLAN 99 Servers + VLAN 50 & VLAN 60 via Switch1/Switch2 Trunk)
enable
configure terminal
hostname R1-SERVERS

interface gigabitEthernet 0/0
 no shutdown
exit
interface gigabitEthernet 0/0.99
 encapsulation dot1Q 99
 ip address 192.168.99.1 255.255.255.0
interface gigabitEthernet 0/0.50
 encapsulation dot1Q 50
 ip address 192.168.50.1 255.255.255.0
 ip helper-address 192.168.99.10
interface gigabitEthernet 0/0.60
 encapsulation dot1Q 60
 ip address 192.168.60.1 255.255.255.0
 ip helper-address 192.168.99.10
exit

interface gigabitEthernet 0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
interface gigabitEthernet 0/2
 ip address 10.0.0.5 255.255.255.252
 no shutdown
exit

router ospf 1
 network 192.168.99.0 0.0.0.255 area 0
 network 192.168.50.0 0.0.0.255 area 0
 network 192.168.60.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.4 0.0.0.3 area 0
exit

! Repeat Sub-Interfaces with "ip helper-address 192.168.99.10", OSPF Area 0, and Restricted SSHv2 (access-class 10) across Router2, Router3, and Router4.
end
write memory
```
