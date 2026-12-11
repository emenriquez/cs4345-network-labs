---
title: "Packet Tracer: IP Addresses"
parent: "Labs and assignments"
nav_order: 15
---

# Packet Tracer: IP Addresses (HW)

Chapter 4/5 · due Nov 5 · 100 pts · activity file `MAC_and_IP_Lab.pka`, provided on Brightspace

This homework uses the Cisco Networking Academy Packet Tracer activity **"Identify MAC and IP Addresses"**. The activity file and its full instructions are Cisco material, so they are not reproduced here: students get them from the Brightspace assignment.

## What students do

Using Packet Tracer's **simulation mode**, follow ICMP echo (ping) packets and record the Ethernet and IP headers at each device along the path.

1. **Local communication.** Ping from host `172.16.31.3` to `172.16.31.2` on the same network. Step the packet through each device and record, for each hop: device, source MAC, destination MAC, source IPv4, destination IPv4. Compare the inbound and outbound PDU details.
2. **Remote communication.** Ping from `172.16.31.3` to `10.10.10.2` through the router. Record the same fields at every hop, including both the inbound and outbound PDUs at the router. Then repeat for the echo reply coming back.

## Submission

- The completed tables (a spreadsheet is fine) for both parts.
- Written answers to the reflection questions in the activity: media types and whether they change PDU handling; what the wireless access point does and the highest layer it uses; which address (source or destination MAC) appears first; what red X and green check marks mean; where the MAC addresses change and why; which device owns which MAC prefix; whether IP addresses ever change; what happens to source and destination in the reply; and why the router's interfaces belong to two different IP networks.

## Teaching point

MAC addresses are rewritten at every router hop, while IP addresses stay end to end. That contrast is the whole point of the exercise.
