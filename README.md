<div align="center">

# 🌳 Spanning Tree Protocol (STP) — How a Frame Travels Through a Looped Switch Network

### Cisco Packet Tracer Lab · Switching Series · MAC Learning + CAM Table + Blocked Port Analysis

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Layer](https://img.shields.io/badge/OSI-Layer%202%20Switching-blueviolet?style=for-the-badge)
![Protocol](https://img.shields.io/badge/Protocol-STP%20(802.1D)-orange?style=for-the-badge)
![Switches](https://img.shields.io/badge/Switches-3%20x%20Catalyst%202950--24-success?style=for-the-badge)
![Loop](https://img.shields.io/badge/Layer%202%20Loop-Prevented-brightgreen?style=for-the-badge)
![Status](https://img.shields.io/badge/Lab-Completed%20%E2%9C%85-brightgreen?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA%20%2F%20CCNP%20SWITCH-red?style=for-the-badge)

**Three switches. One physical loop. One logical path.**
This lab proves, hop by hop, how Spanning Tree blocks a redundant link and how every switch's CAM table confirms the exact path a frame takes.

</div>

---

## 📑 Table of Contents

1. [Lab Objective](#-lab-objective)
2. [Why This Lab Matters](#-why-this-lab-matters)
3. [Topology](#-topology)
4. [Addressing and Port Map](#-addressing-and-port-map)
5. [Concepts Used](#-concepts-used)
6. [Verification Stage by Stage](#-verification-stage-by-stage)
7. [The Complete Frame Path](#-the-complete-frame-path)
8. [Why the Link Was Blocked](#-why-the-link-was-blocked)
9. [Commands Reference](#-commands-reference)
10. [Key Takeaways](#-key-takeaways)
11. [Troubleshooting Notes](#-troubleshooting-notes)
12. [Next Labs](#-next-labs)
13. [Author](#-author)

---

## 🎯 Lab Objective

Build a **triangle of three switches** (a physical Layer 2 loop), then prove three things with real evidence:

| # | Goal | How it is proven |
|---|------|------------------|
| 1 | End-to-end connectivity works | `ping` from PC0 to PC1 and PC2 (0% loss) |
| 2 | Switches learn MAC addresses per port | `show mac-address-table` on SW-A, SW-C, SW-B |
| 3 | STP blocks one link so the loop never forms | Orange (blocked) port on the topology + the frame always choosing the same path |

---

## 💡 Why This Lab Matters

Redundant links are good for uptime, but in Ethernet a loop without protection is a disaster:

- ❌ Ethernet frames have **no TTL**, so a looping frame lives forever
- ❌ **Broadcast storms** eat all bandwidth and the CPU of every switch
- ❌ **MAC table instability** (the same MAC keeps jumping between ports)

✅ **STP (IEEE 802.1D)** solves this by electing a root bridge, choosing the best path, and **blocking** the redundant port. If an active link fails, the blocked port can take over. That is redundancy **without** loops.

---

## 🗺️ Topology

```text
                         ┌──────────────┐
                         │     PC0      │
                         │ 192.168.1.2  │
                         │ 0090.2B89.BAEB│
                         └──────┬───────┘
                                │ Fa0/24
                         ┌──────┴───────┐
                         │    SW-A      │
                         │  2950-24     │
                         └──┬────────┬──┘
                       Fa0/2│        │Fa0/1
              (🟠 BLOCKED)  │        │  (🟢 FORWARDING)
                            │        │
                       Fa0/2│        │Fa0/1
                    ┌───────┴──┐  ┌──┴───────┐
 PC1 ──── Fa0/24 ───┤  SW-B    │  │   SW-C   ├─── PC2
 192.168.1.1        │ 2950-24  ├──┤ 2950-24  │    192.168.1.3
 00E0.F719.B576     └──────────┘  └──────────┘    00D0.FFC9.378A
                          Fa0/3 ──── Fa0/3
```

> 📸 *Add your topology screenshot here:* `![Topology](images/topology.png)`

**Legend**

| Symbol | Meaning |
|:------:|---------|
| 🟢 | Port in **forwarding** state (green dot in Packet Tracer) |
| 🟠 | Port in **blocking** state (orange dot in Packet Tracer) |
| `- - -` | Switch-to-switch links (the physical triangle) |

---

## 📋 Addressing and Port Map

### 🖥️ End Devices (all in VLAN 1, subnet 192.168.1.0/24)

| Device | IP Address | MAC Address | Connected To |
|--------|-----------|-------------|--------------|
| **PC0** | 192.168.1.2 | `0090.2B89.BAEB` | SW-A Fa0/24 |
| **PC1** | 192.168.1.1 | `00E0.F719.B576` | SW-B Fa0/24 |
| **PC2** | 192.168.1.3 | `00D0.FFC9.378A` | SW-C |

### 🔌 Inter-Switch Links (interface MAC addresses shown in the topology)

| Link | Side A | Interface MAC (A) | Side B | Interface MAC (B) | State seen |
|------|--------|-------------------|--------|-------------------|------------|
| **Link 1** | SW-A Fa0/1 | `00e0.b02b.9701` | SW-C Fa0/1 | `0060.700a.ae01` | 🟢 Forwarding (carries the traffic) |
| **Link 2** | SW-A Fa0/2 | `00e0.b02b.9702` | SW-B Fa0/2 | `000b.be45.7c02` | 🟠 Blocked end on SW-A |
| **Link 3** | SW-B Fa0/3 | `000b.be45.7c03` | SW-C Fa0/3 | `0060.700a.ae03` | 🟢 Forwarding |

---

## 📚 Concepts Used

<details>
<summary><b>🔹 MAC Address Learning and the CAM Table</b></summary>

- A switch reads the **source MAC** of every incoming frame and stores `MAC → port` in its **CAM table** (MAC address table).
- Entries are **DYNAMIC** and age out after inactivity.
- When a frame arrives, the switch looks up the **destination MAC**: known → forward out one port, unknown → flood.

</details>

<details>
<summary><b>🔹 Spanning Tree Protocol (802.1D)</b></summary>

- Switches exchange **BPDUs** (Bridge Protocol Data Units).
- One switch is elected **Root Bridge** (lowest Bridge ID = priority + MAC).
- Every non-root switch picks one **Root Port** (best path to the root).
- Each segment gets one **Designated Port**.
- Any port that is neither is placed in **Blocking** and carries no user traffic.

</details>

<details>
<summary><b>🔹 Port Roles and States</b></summary>

| State | Learns MACs | Forwards Frames | Sends/Receives BPDU |
|-------|:-----------:|:---------------:|:-------------------:|
| Blocking | ❌ | ❌ | Receive only |
| Listening | ❌ | ❌ | ✅ |
| Learning | ✅ | ❌ | ✅ |
| Forwarding | ✅ | ✅ | ✅ |

</details>

---

## 🔍 Verification Stage by Stage

### ✅ Stage 1 — End-to-End Connectivity (PC0 → PC1 and PC2)

PC0 pings PC1 (`192.168.1.1`) and PC2 (`192.168.1.3`) from the Command Prompt.

```text
C:\>ping 192.168.1.1

Pinging 192.168.1.1 with 32 bytes of data:

Reply from 192.168.1.1: bytes=32 time<1ms TTL=128
Reply from 192.168.1.1: bytes=32 time<1ms TTL=128
Reply from 192.168.1.1: bytes=32 time<1ms TTL=128
Reply from 192.168.1.1: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.1.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),

C:\>ping 192.168.1.3
Reply from 192.168.1.3: bytes=32 time<1ms TTL=128   (x4)
```

| Check | Result | What it tells us |
|-------|--------|------------------|
| Packets lost | **0%** | Layer 2 path is healthy |
| TTL | **128** | Never decremented, so the traffic stayed inside one broadcast domain (no router) |
| Time | **<1 ms** | Pure switching, no routing delay |

> 📸 `![Stage 1](images/01-ping-test.png)`

---

### ✅ Stage 2 — SW-A CAM Table (First Hop: where does the frame leave?)

**Frame being traced**

| Field | Value |
|-------|-------|
| Source MAC (S.M) | `0090.2B89.BAEB` (PC0) |
| Destination MAC (D.M) | `00E0.F719.B576` (PC1) |

```text
SW-A# show mac-address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0060.700a.ae01    DYNAMIC     Fa0/1
   1    0090.2b89.baeb    DYNAMIC     Fa0/24
   1    00d0.ffc9.378a    DYNAMIC     Fa0/1
   1    00e0.f719.b576    DYNAMIC     Fa0/1     <-- 🎯 destination MAC (PC1)
```

**🔎 Analysis**

| Entry | Port | Meaning |
|-------|------|---------|
| `0090.2b89.baeb` (PC0) | Fa0/24 | PC0 is directly connected here |
| `00e0.f719.b576` (PC1) | **Fa0/1** | SW-A sends the frame **out Fa0/1 toward SW-C**, not toward SW-B directly |
| `00d0.ffc9.378a` (PC2) | Fa0/1 | PC2 also lives behind SW-C |
| `0060.700a.ae01` | Fa0/1 | SW-C's Fa0/1 interface MAC |

> 💬 **Annotation in the lab:** *"packet out in this link"* → Fa0/1

> 📸 `![Stage 2](images/02-swa-mac-table.png)`

---

### ✅ Stage 3 — SW-C CAM Table (Second Hop: the frame is handed to SW-B)

```text
SW-C# show mac-address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    000b.be45.7c03    DYNAMIC     Fa0/3
   1    0090.2b89.baeb    DYNAMIC     Fa0/1
   1    00e0.b02b.9701    DYNAMIC     Fa0/1
   1    00e0.f719.b576    DYNAMIC     Fa0/3     <-- 🎯 destination MAC (PC1)
```

**🔎 Analysis**

| Entry | Port | Meaning |
|-------|------|---------|
| `0090.2b89.baeb` (PC0, the source) | **Fa0/1** | The frame **arrived** from SW-A on Fa0/1 |
| `00e0.f719.b576` (PC1, the destination) | **Fa0/3** | SW-C **forwards it out Fa0/3 toward SW-B** |
| `000b.be45.7c03` | Fa0/3 | SW-B's Fa0/3 interface MAC, so SW-B is the neighbor on that port |

> 💬 **Annotation in the lab:** *"CAM table data exchange in this port"* → Fa0/3

> 📸 `![Stage 3](images/03-swc-mac-table.png)`

---

### ✅ Stage 4 — SW-B CAM Table (Final Hop: the destination)

```text
SW-B# show mac-address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0060.700a.ae03    DYNAMIC     Fa0/3
   1    0090.2b89.baeb    DYNAMIC     Fa0/3
   1    00e0.b02b.9702    DYNAMIC     Fa0/2
   1    00e0.f719.b576    DYNAMIC     Fa0/24    <-- 🎯 PC1 is HERE
```

**🔎 Analysis**

| Entry | Port | Meaning |
|-------|------|---------|
| `0090.2b89.baeb` (PC0, the source) | **Fa0/3** | The frame **arrived from SW-C on Fa0/3**, not from SW-A on Fa0/2 |
| `00e0.f719.b576` (PC1) | **Fa0/24** | PC1 is directly attached, the frame is delivered out this port |

> 💬 **Annotation in the lab:** *"This is Destination"*

> 📸 `![Stage 4](images/04-swb-mac-table.png)`

---

### ✅ Stage 5 — SW-A CAM Table Re-Check (Control Test)

The table was checked on SW-A again a few minutes later in simulation time (`00:19:43`) to confirm the behavior is stable and not a one-time event.

```text
SW-A# show mac-address-table

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0060.700a.ae01    DYNAMIC     Fa0/1
   1    0090.2b89.baeb    DYNAMIC     Fa0/24    <-- only PC0 is local
   1    00d0.ffc9.378a    DYNAMIC     Fa0/1
   1    00e0.f719.b576    DYNAMIC     Fa0/1
```

**🔎 Analysis**

- 🟦 Only **PC0** is learned on **Fa0/24** (the local access port).
- 🟩 **Every other MAC** is learned on **Fa0/1**.
- ❌ **Nothing is learned on Fa0/2**, the port that STP is not using for forwarding.

> 💬 **Annotation in the lab:** *"Now you can see all update just receive on port F0/1"*

> 📸 `![Stage 5](images/05-swa-recheck.png)`

---

### ✅ Stage 6 — STP Working Diagram (The Final Proof)

The final annotated diagram summarizes the whole lab.

> 💬 **Annotation in the lab:** *"Just used this interface because other interface is blocked due to STP"*

```text
 PC0 ──▶ SW-A ══(Fa0/1 → Fa0/1)══▶ SW-C ══(Fa0/3 → Fa0/3)══▶ SW-B ──▶ PC1
                  ✅ forwarding                ✅ forwarding

 SW-A Fa0/2 ✖✖✖ SW-B Fa0/2     🟠 blocked by STP (shorter-looking path is NOT used)
```

> 📸 `![STP Working](images/06-stp-working.png)`

---

## 🧭 The Complete Frame Path

| Hop | Device | Frame enters on | Frame leaves on | Evidence |
|:---:|--------|:---------------:|:---------------:|----------|
| 1 | **PC0** | n/a | NIC | Source: `0090.2B89.BAEB` |
| 2 | **SW-A** | Fa0/24 | **Fa0/1** | PC1 MAC is on Fa0/1 |
| 3 | **SW-C** | Fa0/1 | **Fa0/3** | PC1 MAC is on Fa0/3 |
| 4 | **SW-B** | Fa0/3 | **Fa0/24** | PC1 MAC is on Fa0/24 |
| 5 | **PC1** | NIC | n/a | Destination: `00E0.F719.B576` |

**Result:** the frame takes the **3-switch path** SW-A → SW-C → SW-B, even though SW-A and SW-B are also directly cabled together. The direct link is blocked by STP.

---

## 🚧 Why the Link Was Blocked

If both paths were active, a broadcast sent by PC0 would be copied around the triangle endlessly (a **broadcast storm**). STP prevents this by keeping the topology a **tree**, with exactly one active path between any two switches.

| Without STP | With STP |
|-------------|----------|
| 3 active links forming a loop | 2 active links + 1 blocked |
| Broadcasts circulate forever | Broadcasts stop at the blocked port |
| CAM tables flap constantly | CAM tables stay stable (as seen in Stages 2 to 5) |
| Network becomes unusable | Network works with a backup path ready |

> ℹ️ **Which switch is the root bridge?** Run `show spanning-tree` on all three switches to record the root bridge, root ports, designated ports, and the blocked (alternate) port. Paste the output below for a complete STP record.

```text
SW-A# show spanning-tree
<paste output here>

SW-B# show spanning-tree
<paste output here>

SW-C# show spanning-tree
<paste output here>
```

---

## 🛠️ Commands Reference

```bash
! ---- MAC address table ----
show mac-address-table
show mac-address-table address 00e0.f719.b576
show mac-address-table interface fastEthernet 0/1
clear mac-address-table dynamic

! ---- Spanning Tree ----
show spanning-tree
show spanning-tree vlan 1
show spanning-tree summary
show spanning-tree blockedports

! ---- Connectivity ----
ping 192.168.1.1
ping 192.168.1.3
```

---

## 🎓 Key Takeaways

1. 🔁 **A physical loop is fine, a logical loop is not.** STP keeps redundant cabling and disables the loop in software.
2. 🧠 **A switch forwards by destination MAC.** The CAM table decides the exit port for every frame.
3. 📖 **Source MAC learning builds the CAM table.** PC0's MAC appeared on Fa0/24 (SW-A), Fa0/1 (SW-C) and Fa0/3 (SW-B), which is exactly the direction it came from.
4. 🧭 **The CAM table reveals the real path.** Reading it hop by hop reconstructs the frame's journey without a sniffer.
5. 🚫 **A blocked port is silent for user traffic.** Nothing about PC0 or PC1 was learned through the blocked link.
6. 📈 **The shortest-looking path is not always the active path.** STP chooses by root-path cost and Bridge ID, not by how many cables you see.
7. 🛡️ **Redundancy is preserved.** If an active link fails, STP re-converges and unblocks the standby port.

---

## 🧯 Troubleshooting Notes

| Symptom | Likely cause | Check |
|---------|--------------|-------|
| Ping fails across switches | Port blocked or down | `show spanning-tree`, `show ip interface brief` (PCs), link lights |
| MAC keeps moving between ports | Layer 2 loop / STP disabled | `show mac-address-table` repeatedly |
| Unexpected path used | Different root bridge than expected | `show spanning-tree` → root ID |
| Port stuck orange in Packet Tracer | Normal while STP converges (listening/learning) | Wait about 30 to 50 seconds |

---

## 🚀 Next Labs

- [ ] Hard-set the **root bridge** with `spanning-tree vlan 1 priority 4096`
- [ ] **PortFast** and **BPDU Guard** on access ports
- [ ] **PVST+ / Rapid-PVST+** and faster convergence
- [ ] **EtherChannel** to use multiple links without STP blocking them
- [ ] Simulate a **link failure** and watch the blocked port take over

---

## 👨‍💻 Author

<div align="center">

**Maaz Khan**
CCNA-Certified Network and NOC Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-maazkhanms-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maazkhanms)
[![GitHub](https://img.shields.io/badge/GitHub-maazkhanms-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/maazkhanms)

⭐ If this lab helped you, give the repo a star!

</div>

---

<div align="center">

`#CCNA` `#CCNP` `#STP` `#SpanningTree` `#Switching` `#CiscoPacketTracer` `#Networking` `#Layer2`

</div>
