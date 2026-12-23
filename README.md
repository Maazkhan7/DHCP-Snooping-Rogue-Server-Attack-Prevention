# 🛡️ DHCP Snooping — Rogue Server Attack Prevention

> **Block Man-in-the-Middle attacks at Layer 2** — Configure Cisco switch-level DHCP Snooping to stop rogue DHCP servers before they compromise a single client.

---

![Cisco](https://img.shields.io/badge/Cisco-PacketTracer-1ba0d7?style=flat-square&logo=cisco&logoColor=white)
![Security](https://img.shields.io/badge/Security-DHCP%20Snooping-dc2626?style=flat-square)
![Layer](https://img.shields.io/badge/Layer-2%20Switch%20Hardening-7c3aed?style=flat-square)
![Clients](https://img.shields.io/badge/Clients%20Protected-4-16a34a?style=flat-square)
![Attacker](https://img.shields.io/badge/Rogue%20Server-Blocked%20100%25-dc2626?style=flat-square)
![Level](https://img.shields.io/badge/Level-CCNA%20200--301-ef4444?style=flat-square)

---

## 📋 Table of Contents

- [The Attack Scenario](#-the-attack-scenario)
- [Topology](#-topology)
- [IP Addressing](#-ip-addressing)
- [How DHCP Snooping Works](#-how-dhcp-snooping-works)
- [Full Configuration](#-full-configuration)
- [Verification](#-verification-outputs)
- [Key Learning Outcomes](#-key-learning-outcomes)
- [How to Run](#-how-to-run)

---

## ⚔️ The Attack Scenario

Without DHCP Snooping, **any device on the network can act as a DHCP server.**

```
WITHOUT DHCP SNOOPING:
  Client → DHCP Discover (broadcast)
  Attacker → DHCP Offer: "Your IP = 192.168.2.x, Gateway = ME (192.168.2.1)"
  Client → Accepts! All traffic now routes through ATTACKER ← MitM Attack!

WITH DHCP SNOOPING:
  Client → DHCP Discover (broadcast)
  Attacker → DHCP Offer: DROPPED by switch ❌
  Real Server → DHCP Offer: Forwarded ✅
  Client → Gets legitimate IP + real gateway. Attacker = invisible.
```

**This lab simulates and defeats exactly that attack.**

---

## 🗺️ Topology

![Network topology](images/topology.png)

```
                    ┌─────────────────────┐
                    │   2950-24 Switch1   │
                    └──────────┬──────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
   ┌──────┴──────┐      ┌──────┴──────┐      ┌─────┴──────┐
   │  CLIENTS    │      │ DHCP SERVER │      │  ATTACKER  │
   │  Fa0/1-4    │      │   Fa0/23    │      │   Fa0/24   │
   │             │      │ 192.168.1.2 │      │ 192.168.2.2│
   │ PC1 PC2     │      │ (TRUSTED ✅)│      │(UNTRUSTED❌)│
   │ PC3 Laptop4 │      └─────────────┘      └────────────┘
   │ (UNTRUSTED) │
   └─────────────┘

CLIENT ZONE: 192.168.1.0/24
```

---

## 📊 IP Addressing

| Device | Port | IP Address | Trust Status | Rate Limit |
|--------|------|-----------|-------------|-----------|
| CLIENT PC1 | Fa0/1 | DHCP → 192.168.1.10 | ❌ Untrusted | 15 pps |
| CLIENT PC2 | Fa0/2 | DHCP → 192.168.1.11 | ❌ Untrusted | 15 pps |
| CLIENT PC3 | Fa0/3 | DHCP → 192.168.1.12 | ❌ Untrusted | 15 pps |
| Client Laptop4 | Fa0/4 | DHCP → 192.168.1.13 | ❌ Untrusted | 15 pps |
| DHCP SERVER | Fa0/23 | 192.168.1.2 (Static) | ✅ Trusted | Unlimited |
| ATTACKER | Fa0/24 | 192.168.2.2 (Static) | ❌ Untrusted | 15 pps |

---

## 🔍 How DHCP Snooping Works

```
DHCP MESSAGE TYPE          UNTRUSTED PORT      TRUSTED PORT
─────────────────────────────────────────────────────────
DHCP Discover (client)   →   ALLOWED ✅         ALLOWED ✅
DHCP Request  (client)   →   ALLOWED ✅         ALLOWED ✅
DHCP Offer    (server)   →   DROPPED ❌         ALLOWED ✅
DHCP Ack      (server)   →   DROPPED ❌         ALLOWED ✅
```

The switch **only allows DHCP Offer/Ack packets from trusted ports.**
Since Fa0/24 (Attacker) is untrusted — its Offers are silently dropped.

**Rate limiting** on untrusted ports prevents DHCP Starvation attacks:
- A compromised client flooding 1000 DISCOVER/sec → capped at 15/sec
- Protects the DHCP server's IP pool from being exhausted

---

## 🔧 Full Configuration

### DHCP Server (Server-PT)

```
Desktop → IP Configuration:
  IP Address  : 192.168.1.2
  Subnet Mask : 255.255.255.0
  Gateway     : (leave blank)

Services → DHCP → ON:
  Pool Name   : Vlan 1
  Gateway     : 192.168.1.1
  DNS         : 8.8.8.8
  Start IP    : 192.168.1.10
  Subnet Mask : 255.255.255.0
  Max Users   : 246
  → Add → Save
```

### Attacker (Server-PT)

```
Services → DHCP → OFF (toggle red)
```

### Switch1 — Complete CLI Configuration

```cisco
Switch>enable
Switch#configure terminal

! ═══════════════════════════════════════
! GLOBAL DHCP SNOOPING
! ═══════════════════════════════════════
Switch(config)#ip dhcp snooping
Switch(config)#ip dhcp snooping vlan 1
Switch(config)#no ip dhcp snooping information option

! ═══════════════════════════════════════
! TRUSTED PORT — DHCP SERVER ONLY
! ═══════════════════════════════════════
Switch(config)#interface fastEthernet 0/23
Switch(config-if)#ip dhcp snooping trust
Switch(config-if)#exit

! ═══════════════════════════════════════
! UNTRUSTED — CLIENT PORTS (rate limited)
! ═══════════════════════════════════════
Switch(config)#interface fastEthernet 0/1
Switch(config-if)#ip dhcp snooping limit rate 15
Switch(config-if)#exit

Switch(config)#interface fastEthernet 0/2
Switch(config-if)#ip dhcp snooping limit rate 15
Switch(config-if)#exit

Switch(config)#interface fastEthernet 0/3
Switch(config-if)#ip dhcp snooping limit rate 15
Switch(config-if)#exit

Switch(config)#interface fastEthernet 0/4
Switch(config-if)#ip dhcp snooping limit rate 15
Switch(config-if)#exit

! ═══════════════════════════════════════
! ATTACKER PORT — Untrusted + Rate Limited
! ═══════════════════════════════════════
Switch(config)#interface fastEthernet 0/24
Switch(config-if)#no ip dhcp snooping trust
Switch(config-if)#ip dhcp snooping limit rate 15
Switch(config-if)#exit

Switch(config)#end
Switch#write memory
```

---

## ✅ Verification Outputs

### show ip dhcp snooping

```
Switch DHCP snooping is enabled
DHCP snooping is configured on following VLANs: 1
Insertion of option 82 is disabled
Option 82 on untrusted port is not allowed
Verification of hwaddr field is enabled

Interface           Trusted    Rate limit (pps)
--------------------  -------    ----------------
FastEthernet0/1       no         15
FastEthernet0/2       no         15
FastEthernet0/3       no         15
FastEthernet0/4       no         15
FastEthernet0/23      yes        unlimited        ← DHCP Server ✅
FastEthernet0/24      no         15               ← Attacker ❌
```

### show ip dhcp snooping binding

```
MacAddress          IpAddress       Lease(sec)  Type          VLAN  Interface
------------------  --------------  ----------  ------------  ----  ------------------
00:50:0F:4A:18:BB   192.168.1.10    86400       dhcp-snooping  1    FastEthernet0/1  ✅
00:02:17:E8:34:59   192.168.1.11    86400       dhcp-snooping  1    FastEthernet0/2  ✅
00:05:5E:67:A6:5D   192.168.1.12    86400       dhcp-snooping  1    FastEthernet0/3  ✅
00:60:2F:0E:D5:2A   192.168.1.13    86400       dhcp-snooping  1    FastEthernet0/4  ✅

Total number of bindings: 4
```

> All 4 clients got IPs from the **real server only** — attacker issued zero IPs!

---

## 🧪 Attack Proof Test

```
1. Enable Attacker DHCP service
2. On any client: ipconfig /release → ipconfig /renew
3. Check client IP:

   Without Snooping → 192.168.2.x  (ATTACKER WON 💀)
   With Snooping    → 192.168.1.x  (REAL SERVER WON 🛡️)
```

---

## 📚 Key Learning Outcomes

| Concept | What Was Learned |
|---------|-----------------|
| **DHCP Snooping globally** | `ip dhcp snooping` enables the feature; ports default to untrusted |
| **VLAN binding** | `ip dhcp snooping vlan 1` — must specify which VLANs to protect |
| **Trusted ports** | Only ports toward legitimate DHCP servers get `ip dhcp snooping trust` |
| **Rate limiting** | Prevents DHCP starvation attacks from client ports |
| **Option 82** | Must disable in Packet Tracer with `no ip dhcp snooping information option` |
| **Binding table** | Switch builds MAC→IP→Port map — used by Dynamic ARP Inspection (DAI) too |
| **Attack vs defense** | Snooping blocks Offer/Ack from untrusted ports — not just rate limits |

---

## 🚀 How to Run

1. Open `DHCP_SNOOPING.pkt` in Cisco Packet Tracer 8.x+
2. Wait for all links to go green
3. Apply switch config from the CLI section above
4. Enable DHCP Server service (Services → DHCP → ON)
5. On each client: Desktop → IP Configuration → DHCP
6. Run `ipconfig /release` then `ipconfig /renew`
7. Verify with `show ip dhcp snooping binding` on switch

**To test the attack:**
- Enable Attacker's DHCP service
- Release/renew on a client
- Observe: IP stays in 192.168.1.x range — attacker is blocked!

---

## 🏷️ Tags

`#CCNA` `#DHCPSnooping` `#NetworkSecurity` `#Cisco` `#PacketTracer` `#Layer2Security` `#SwitchHardening` `#CyberSecurity` `#MITMPrevention` `#RogueServer` `#CiscoLab` `#NetworkDefense`

---

*Part of CCNA 200-301 exam preparation — covering domain: Infrastructure Security (Network Security Fundamentals).*

---

## 📸 Screenshots

**Switch DHCP snooping**

![Switch DHCP snooping](images/01-switch-dhcp-snooping.png)

**Switch DHCP snooping binding**

![Switch DHCP snooping binding](images/02-switch-dhcp-snooping-binding.png)

**Switch DHCP snooping status**

![Switch DHCP snooping status](images/03-switch-dhcp-snooping-status.png)

**Switch DHCP snooping database**

![Switch DHCP snooping database](images/04-switch-dhcp-snooping-database.png)
