---
title: "Packet Tracer: Configuring NAT (HW)"
parent: "Labs and assignments"
---

# Packet Tracer: NAT (HW)

Chapter 4/5 · due Nov 17 · 100 pts · activity file: [`NAT.pka`](files/NAT.pka)

**Submission:** First, complete the Packet Tracer "Bunker" activity (`NAT.pka`). Once you have verified your network connectivity, answer the questions below to demonstrate your understanding of the logic behind the commands. Submit your answers as a text entry or file upload.

## 1. Multiplexing

In Part 3, you used the keyword `overload` to allow multiple internal PCs (Scientist 1, Scientist 2, etc.) to browse the web using the **single** public IP address of the router.

When the router receives a reply packet from Google destined for `203.0.113.1`, how does it know whether to forward that packet to Scientist 1 or Scientist 2? What specific piece of information in the TCP/UDP header does the router use to make this decision?

## 2. "Privacy" via NAT

In Part 4, you explicitly created a static rule to allow traffic on port 80 to reach the internal server.

If an attacker tries to SSH (port 22) into your router's public IP (`203.0.113.1`), will that traffic be forwarded to the internal server? Why or why not? Does NAT act as a firewall in this scenario?

## 3. The "Two Server" problem

Imagine your boss buys a **second** internal web server (Server 2) hosting a different website. He wants the public to access this new site using standard HTTP (port 80) via the **same** public IP address you are already using.

Is it possible to create a second static NAT rule that maps `203.0.113.1:80` to Server 2? If not, what limitation of the router prevents this, and how would you fix it?

## 4. Private IP locating

In Step 2, you were instructed to leave the Default Gateway **blank** on the Internet Server. If, instead of configuring NAT, we pointed the Default Gateway of the Internet Server at the router, the ping would work just fine even though it is a private address. Consider and explain why this would work, and why it could not work on the "real" public internet.
