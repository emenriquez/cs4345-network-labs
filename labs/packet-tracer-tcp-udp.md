---
title: "Packet Tracer: TCP vs. UDP"
parent: "Labs and assignments"
nav_order: 10
---

# Packet Tracer: TCP vs. UDP (HW)

Chapter 3 · due Oct 22 · 100 pts · activity file: [`TCP_UDP.pka`](files/TCP_UDP.pka)

**Submission:** Complete the linked lab in Packet Tracer (`TCP_UDP.pka`). Once you have visualized the difference between TCP and UDP, complete and submit your responses to the questions below.

## 1. TCP calculation

In Part 3, you saw that TCP requires a "3-way handshake" (SYN, SYN-ACK, ACK) before any real data (HTTP) can be sent.

If the round-trip time (latency) between Earth and Mars is 20 minutes, how much time is "wasted" just setting up the connection before we can even ask for the first photo?

## 2. Sending without reliability

In Part 4, the UDP packet left the PC immediately without checking whether the Rover was ready to receive it.

If you were designing a video streaming service (like YouTube or Twitch), would you use TCP or UDP? Consider what happens if a single frame of video is lost, as we saw in Part 5.

## 3. Improvements

In this scenario, scientists might want to create new protocols that send as quickly as possible (UDP) but integrate some reliability component. Where (in which layer, for example) would they do this?
