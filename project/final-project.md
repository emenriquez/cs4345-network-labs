---
title: "Network Application Project"
parent: "Final project"
nav_order: 1
---

# Network Application Project

Final course project · 100 pts · teams of up to 2 · due Dec 7 (Fall 2026) · graded with the [rubric](rubric.md)

## Task

Complete an implementation of a project involving computer networks. You may complete one from the [suggestions](#project-suggestions) below, but you are welcome to search around and propose your own if you find something that can be completed in a couple of weeks. You can team up (up to 2 people per team).

## Submission

A short report that includes the following.

### 1. Explanation of the project

- A brief overview. Explain what the project aims to achieve and its relevance in the context of computer networks.
- The motivations behind the project. Why would someone want to build or implement this network solution? Highlight real-world scenarios where such a system would be valuable (for example improving network security or communication efficiency).

### 2. Breakdown of your implementation

Provide detailed information about how the project was implemented. If it is a virtual network using VMs, include:

- **Network topology:** the layout of the network. How many VMs were used? What roles did they play (routers, switches, servers)?
- **Configuration details:** any specific configurations made (IP addresses, subnetting, routing protocols, etc.).
- **Communication flow:** how data flows within the network. Use diagrams to visualize the connections.
- **Tools and technologies:** the tools, software and platforms used (for example VirtualBox, TrueNAS, OpenVPN).

If it is a physical setup, include images or diagrams showing the physical connections between devices.

### 3. Demonstration

Show the project in action through any of:

- **Screenshots** of relevant screens from your VMs (terminal windows, network configuration screens).
- **Video:** a short recording of how the network functions, highlighting key features.
- **GitHub repository:** if applicable, a link to a repository with the code and configuration files, and a README with instructions for setting up and running the project.
- **Sample data:** if your project involves data transfer (file sharing, communication), demonstrate it with sample data.

Make sure the demonstration aligns with the project's objectives.

### 4. Citations

- Acknowledge any external sources: tutorials, documentation, research papers or other references.
- Cite them in a consistent style (APA, MLA, IEEE). A citation generator such as [MyBib](https://www.mybib.com/) is fine.

## Project suggestions

Try to brainstorm your own ideas first. These suggestions focus on layers most people never touch and that lecture did not cover: the **Physical layer** (signals) and the **Link layer** (frames: MACs, ARP, VLANs). They are good exercises for understanding what happens "under the hood", and can become a unique part of a portfolio.

### 1. Ethernet chat

Build a tiny chat protocol that runs on **raw Ethernet frames** (Layer 2 only, no IP addresses).

- Make a sender and receiver that communicate using custom Ethernet frames, between your machine and a VM, between VMs, or between physical systems. Use or design a tiny message format with a header and payload.
- Set destination MAC addresses manually to keep it easy (or start by broadcasting).
- Receive frames on the interface and decode your protocol.
- Python is recommended (Scapy is great). Wireshark is good for showing the traffic, but you can also demonstrate with your scripts and chatting in the console.
- Starting point: [How to use Scapy for Python networking](https://www.freecodecamp.org/news/how-to-use-scapy-python-networking/) (freeCodeCamp).

### 2. Bluetooth proximity trigger (digital handshake or contact logging)

Peer-to-peer discovery without Wi-Fi routing: devices detect each other by proximity, as in contact tracing or item-tag tracking.

- Build a script that advertises a "service" and detects nearby devices running the same service, then keep a log of "contact events" with timestamps and device identifiers.
- There are likely many extensions you can explore.
- Starting points: [Build a Bluetooth scanner in Python](https://thepythoncode.com/article/build-a-bluetooth-scanner-in-python) (article), and a [video on Bluetooth chat using the socket library](https://www.youtube.com/watch?v=8pMaR-WUc6U).

### 3. Transmit data over sound

Build something on the physical layer by transmitting bits using sound via speaker and microphone.

- The sender converts text to bits to tones (two frequencies or any simple scheme).
- The receiver takes microphone input, detects the tone, and recovers bits and then text.
- A project called Audio Modem does this, but the approach is simple enough to build your own.
- Python audio libraries are good for this: see [this guide to audio processing in Python](https://dev.to/nithinbharathwaj/complete-guide-to-audio-processing-in-python-from-spectrograms-to-real-time-applications-30hb) and a [librosa video](https://www.youtube.com/watch?v=mUeRxXwtZAs).
- You could even generate voice and have the receiver listen and decode it.
- Two-way communication or reliable data transmission tools would make this project stronger.

### 4. Simulate an ARP (man-in-the-middle) attack, or another network attack

The link layer trusts everyone by default. Demonstrate why that is dangerous by performing **ARP spoofing** in a controlled lab environment.

- Set up 3 VMs (victim, attacker, gateway). Trick the victim into thinking your machine is the router, then show you can see traffic intended for the internet.
- A good second step is to research and implement a defense against your own attack to secure your toy network.
- Tutorial: [Building an ARP spoofer using Scapy](https://thepythoncode.com/article/building-arp-spoofer-using-scapy).
- Any other network attack is fine here, as long as you do it **responsibly**. This is educational only, to learn how things work and how to protect them.

### 5. Build a mini "home network" with VLANs on a VM or small computer

A good way to see what a router is and how it can be emulated on any computer. Use it to isolate maybe-vulnerable devices from sensitive ones, and build a small live dashboard that makes the segmentation visible.

- Build a virtual "switch/router" VM that enforces VLAN segmentation.
- Make two endpoint VMs to simulate isolation: an "insecure IoT" device (VLAN 10) and a "secure laptop" (VLAN 20). You could also build a "guest network" that can only reach one device or service.
- A live monitor script that shows what traffic is happening (and what is blocked) is helpful.
- Useful tools: Linux bridge or Open vSwitch (either is fine). Python with Scapy is optional for monitoring; Wireshark is good for confirmation.
- Starting point: the [Scapy tutorial](https://www.freecodecamp.org/news/how-to-use-scapy-python-networking/) above.

### 6. Bonus: a mini network of VMs with containers and Proxmox

If you have spare hardware: build a VM platform with Proxmox (an industry-standard tool), run some containers, and set up a network between them. See [this NetworkChuck video](https://www.youtube.com/watch?v=_u8qTN3cCnQ) for a start.
