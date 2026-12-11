---
title: "Concept Activity: Secrets and Keys (HW)"
parent: Labs and assignments
---

# Concept Activity: Secrets and Keys (HW)

Chapter 4/5 · due Nov 10 · 100 pts

**Submission:** This is a pretty light assignment, mostly to explore introductory concepts of encryption and secure communication, since it will be important for us. There are **3 concept/discussion questions**. The most important part is to start considering what these things are and what the implications are for us.

## Part 1: The Mechanics (Diffie-Hellman)

Watch a video on the mechanics of Diffie-Hellman, which is used to secure communication in SSH (the video is embedded in Brightspace; link not captured here).

**Question:** Before moving on, imagine how an attacker in between the two parties (a "man-in-the-middle") could break this if they can intercept and control the messages between the two parties trying to establish a secret.

## Part 2: Firewalls

Network administrators deploy firewalls to protect infrastructure. A large part of their job is to create rules like "Block all malware" or "Block exfiltration of database files", or to allow certain inbound or outbound IP addresses and types of traffic.

If a user establishes an SSH session to a machine from inside to outside the network using Diffie-Hellman key exchange, and has root access to the "outside" machine, consider what a firewall can and cannot see about the traffic after the handshake.

**Question:** If a hacker uses an encrypted SSH tunnel to steal a file, or sends a virus over an HTTPS link, **can the firewall see it to stop it?** Explain.

## Part 3: E2E Encryption Ban

Governments have historically proposed "backdoors" or bans on end-to-end encryption to aid law enforcement. They want a "Master Key" to unlock communications.

**Question:** Think about the Diffie-Hellman process described above. Is it actually possible to "ban" strong encryption? Even if companies like Meta or Apple agreed, what would it actually mean for encryption?

## Part 4: The Critical Flaw (Man-in-the-Middle)

Diffie-Hellman is great at establishing a secure channel, but it has one massive flaw with man-in-the-middle attacks. Try to complete Part 1 first before reading on. (Collapsed "Click to Reveal" section in Brightspace.)

**MITM attack.** You (Alice) try to do a key exchange with your Bank (Bob). A hacker (Eve) intercepts your traffic.

- Eve does a DH exchange with Alice (pretending to be the Bank).
- Eve does a DH exchange with the Bank (pretending to be Alice).

Both connections are perfectly encrypted, but Eve reads everything in the middle. A second video (embedded in Brightspace) explains how RSA is used to prevent this by verifying identity. That is the important part of the "key pairs" generated in class with the VMs.
