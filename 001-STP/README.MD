
# Spanning Tree Protocol (STP)

## Overview

Spanning Tree Protocol (STP) is a Layer 2 protocol that prevents switching loops while maintaining network redundancy.

In Ethernet networks, redundant links are important because they provide backup paths if a cable or switch fails. However, these redundant links can create switching loops that can seriously affect network performance.

STP prevents these loops by placing redundant ports into a blocking state while keeping them available as backup paths.

---

# Why Do We Need STP?

Redundant links improve network reliability by providing alternative paths between switches.

If the primary link fails, the backup link can immediately take over, reducing or eliminating network downtime.

Without STP, redundant links can create Layer 2 loops, resulting in:

- Broadcast storms
- MAC address table instability (MAC flapping)
- Duplicate frames

STP allows network redundancy while preventing these problems.

---

# What Problems Does STP Solve?

## 1. Broadcast Storm

A broadcast frame continues circulating around a switching loop because Ethernet frames do not contain a mechanism to limit the number of times they are forwarded.

This can consume all available bandwidth and make the network unusable.

---

## 2. MAC Address Table Instability

Switches learn MAC addresses by observing incoming frames.

When a loop exists, the same MAC address may appear on multiple ports, causing the MAC address table to constantly change. This behaviour is known as MAC address table instability or MAC flapping.

---

## 3. Duplicate Frames

A single Ethernet frame may reach its destination multiple times through different paths, resulting in duplicate frames being delivered to end devices.

---

# Bridge Protocol Data Unit (BPDU)

A Bridge Protocol Data Unit (BPDU) is a special control message exchanged between switches running STP.

BPDUs are used to:

- Elect the Root Bridge
- Determine the best path to the Root Bridge
- Exchange STP information
- Detect topology changes
- Maintain a loop-free network

If a switch stops receiving expected BPDUs, STP detects a topology change and recalculates the spanning tree if necessary.

---

# Root Bridge

The Root Bridge is the central reference switch used by STP to build a loop-free topology.

Every network running STP has exactly one Root Bridge.

The Root Bridge is elected using the Bridge ID (BID).

Bridge ID consists of:

Bridge Priority + MAC Address

The switch with the lowest Bridge ID becomes the Root Bridge.

If two switches have the same priority, the switch with the lowest MAC address becomes the Root Bridge.

---

# Root Port

Every non-root switch selects one Root Port.

The Root Port is the port with the lowest total path cost to reach the Root Bridge.

The Root Bridge does not have any Root Ports.

---

# Designated Port

A Designated Port is the port on a network segment that forwards traffic toward the Root Bridge.

Every network segment has one Designated Port.

All ports on the Root Bridge are Designated Ports.

---

# Blocking Port

A Blocking Port is a redundant port that STP places into a blocking state to prevent switching loops.

The blocked port does not forward normal user traffic but continues listening for BPDUs.

If the active path fails, STP can transition the blocked port into a forwarding state.

---

# Key Facts

| Feature | Description |
|----------|-------------|
| OSI Layer | Layer 2 (Data Link Layer) |
| Protocol | Spanning Tree Protocol (STP) |
| Main Purpose | Prevent Layer 2 switching loops |
| Standard | IEEE 802.1D |
| Messages Used | BPDUs |
| Root Bridge | Switch with the lowest Bridge ID |
| Root Port | Lowest-cost path to the Root Bridge |
| Designated Port | Forwarding port for each network segment |
| Blocking Port | Prevents switching loops |

---

# Summary

STP allows networks to use redundant links for fault tolerance while preventing Layer 2 loops.

It achieves this by electing a Root Bridge, selecting the lowest-cost paths to the Root Bridge, assigning Designated Ports, and placing redundant ports into a blocking state.

This creates a stable, loop-free Ethernet network while maintaining backup paths for high availability.

---

## Progress

- [x] Why STP is needed
- [x] Broadcast storms
- [x] MAC address table instability
- [x] Duplicate frames
- [x] BPDUs
- [x] Root Bridge
- [x] Root Port
- [x] Designated Port
- [ ] Path Cost
- [ ] Port States
- [ ] Timers
- [ ] Packet Tracer Labs
