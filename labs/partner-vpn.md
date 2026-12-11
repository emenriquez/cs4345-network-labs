---
title: "Partner VPN"
parent: "Labs and assignments"
nav_order: 19
---

# Lab: Partner VPN (Cross-Organization Tunnel)

You and a partner each represent a different **organization**. Each organization has its own server (your AWS VM) on its own network, and the two are separated by the public internet. Your job is to build a secure, encrypted link between the two servers so you can share sensitive data.

You will do this with **WireGuard**, a modern VPN (Virtual Private Network). It creates a **tunnel**: each server gets an extra private "tunnel" IP address (`10.200.0.1` and `10.200.0.2`), and anything you send to those addresses is encrypted and carried across the internet inside UDP packets on port **51820**.

![Peer A's VM, example public IP 203.0.113.25 and tunnel IP 10.200.0.1, connects across the public internet to Peer B's VM, example public IP 198.51.100.7 and tunnel IP 10.200.0.2, through an encrypted WireGuard tunnel on UDP port 51820.](https://emenriquez.github.io/cs4345-network-labs/img/vpn-1-overview.png)

*Figure 1: What you will build: two organizations joined by an encrypted tunnel across the internet.*

**Submission:** Upload screenshots of your terminal showing (1) a successful `ping` to your partner's tunnel IP, (2) the output of `sudo wg show` with a "latest handshake" line, and (3) a short chat with your partner over the tunnel (Part 6).

**Quick links:** [our AWS Academy course](https://awsacademy.instructure.com/courses/187061) · [Launch AWS Academy Learner Lab](https://awsacademy.instructure.com/courses/187061/modules/items/18483553)

**How to read the commands below:** values written as `PASTE_..._HERE` are placeholders that you must replace.

- `PASTE_YOUR_PRIVATE_KEY_HERE` is something from **your own** VM (your private key).
- `PASTE_YOUR_PARTNERS_PUBLIC_KEY_HERE` and the `Endpoint` address are things **your partner** sends you (their public key and their VM's public IP). The IPs 203.0.113.25 and 198.51.100.7 are only examples.

Replace only those values and keep the rest of the line as it is (for example `Endpoint =` and `:51820` stay).

## Part 1: The Negotiation (with your partner)

Before you type a single command, find a partner and agree on:

| Role | Tunnel IP | Chat role (Part 6) |
| --- | --- | --- |
| **Peer A** | `10.200.0.1` | Listener (server) |
| **Peer B** | `10.200.0.2` | Talker (client) |

**Shared password?** Not needed. WireGuard uses public/private key pairs instead. You will exchange *public* keys in Part 3.

**No partner today?** Launch a second VM in your own account (same settings as `networks-vm`, for example named `networks-vm-b`) and play both roles, one terminal per VM.

## Part 2: Prepare Your Gateway (on your own)

Each of you uses your own VM from earlier in the course as your organization's "gateway" server.

1. **Start your VM:** open [Launch AWS Academy Learner Lab](https://awsacademy.instructure.com/courses/187061/modules/items/18483553) (or [our AWS Academy course](https://awsacademy.instructure.com/courses/187061) → Modules → Launch AWS Academy Learner Lab), click **Start Lab** and wait for green. In the AWS Console go to EC2 → Instances and note your VM's current **Public IPv4 address**. It changes every time you Start Lab, so do this whole lab in one sitting with your partner.
2. **Open the firewall for WireGuard:**
   1. EC2 → Instances → select your VM → **Security** tab → click the security group name (it starts with `sg-`).
   2. Click **Edit inbound rules** → **Add rule**.
   3. **Type:** Custom UDP   **Port range:** `51820`   **Source:** Anywhere-IPv4   **Description:** `WireGuard`
   4. Click **Save rules**. Keep the existing SSH rule (TCP 22) as it is.
3. **SSH in** to your VM from a terminal (for example `ssh networks-vm` if you set up the alias in the SSH Workflow activity).
4. **Install WireGuard:**

   ```
   sudo apt update && sudo apt install -y wireguard
   ```

**Why is it OK to open UDP 51820 to everyone?** WireGuard silently ignores every packet that isn't signed with a key it knows. It doesn't even reply, so to a stranger scanning the internet, the port looks closed.

## Part 3: Key Generation

Each of you creates your own cryptographic identity: a **private key** (stays on your VM, never shared) and a **public key** (safe to share).

![Each VM holds its own private key, which never leaves it, and the public key made from it. The partners exchange public keys, so each VM also holds the partner's public key, which goes into wg0.conf.](https://emenriquez.github.io/cs4345-network-labs/img/vpn-2-keys.png)

*Figure 2: Who holds which key. Each of you keeps your private key and sends only your public key.*

```
umask 077
wg genkey | tee privatekey | wg pubkey > publickey
cat publickey
```

**Command breakdown:**

- `umask 077`: files you create from now on (in this terminal session) can only be read by you. Your private key needs that.
- `wg genkey`: the **source**. Creates a random 256-bit private key.
- `|` (pipe): passes that key to the next command instead of printing it on the screen.
- `tee privatekey`: the **splitter**. Like a T-shaped pipe, it saves the key to a file named `privatekey` **and** passes it on.
- `wg pubkey`: the **calculator**. Computes the public key from the private key.
- `> publickey`: the **redirect**. Saves the public key to a file named `publickey`.

*Result: both keys, in two files, from one command.*

**Exchange with your partner (chat, email, ...):**

- Your **public key** (the output of `cat publickey`, a line of about 44 characters ending in `=`)
- Your VM's **Public IPv4 address** from the EC2 console

You cannot go on until you have both of your partner's values. **Never send your private key** to anyone.

## Part 4: Tunnel Configuration

Each config file has two halves: `[Interface]` describes **you**, and `[Peer]` describes **your partner**, built from the information your partner sent you.

![Peer A's and Peer B's wg0.conf side by side. The Interface section of each describes that peer itself; the Peer section describes the partner. Arrows show B's public key, B's public IP and port, and B's tunnel IP becoming the PublicKey, Endpoint and AllowedIPs lines of A's Peer section.](https://emenriquez.github.io/cs4345-network-labs/img/vpn-3-configs.png)

*Figure 3: The two config files mirror each other: your [Peer] section is your partner's information.*

1. Show your private key so you can copy it (only you should see this):

   ```
   cat privatekey
   ```
2. Create the tunnel configuration file:

   ```
   sudo nano /etc/wireguard/wg0.conf
   ```
3. Type in the configuration for your role and replace the three placeholder values (the private key, your partner's public key and your partner's `Endpoint` IP). In the example, Peer A's VM is at 203.0.113.25 and Peer B's VM is at 198.51.100.7.

   ### If you are Peer A (10.200.0.1):

   ```
   [Interface]
   PrivateKey = PASTE_YOUR_PRIVATE_KEY_HERE
   Address = 10.200.0.1/24
   ListenPort = 51820

   [Peer]
   PublicKey = PASTE_YOUR_PARTNERS_PUBLIC_KEY_HERE
   Endpoint = 198.51.100.7:51820
   AllowedIPs = 10.200.0.2/32
   ```

   ### If you are Peer B (10.200.0.2):

   ```
   [Interface]
   PrivateKey = PASTE_YOUR_PRIVATE_KEY_HERE
   Address = 10.200.0.2/24
   ListenPort = 51820

   [Peer]
   PublicKey = PASTE_YOUR_PARTNERS_PUBLIC_KEY_HERE
   Endpoint = 203.0.113.25:51820
   AllowedIPs = 10.200.0.1/32
   ```

   | Line | Replace with | Where it comes from |
   | --- | --- | --- |
   | `PrivateKey` | Your private key | Output of `cat privatekey` on your VM |
   | `PublicKey` | Your partner's public key | Your partner sends it (Part 3) |
   | `Endpoint` | Your partner's public IP (keep `:51820`) | Your partner sends it (Part 3). It changes every time they Start Lab |

   Pasting in the terminal: **right-click** or `Ctrl+Shift+V` (Windows/Linux), `Cmd+V` (Mac).
4. Save and exit nano: `Ctrl+O`, `Enter`, then `Ctrl+X`.
5. Lock the file down (it contains your private key):

   ```
   sudo chmod 600 /etc/wireguard/wg0.conf
   ```

**Why a 10.200.x.x address?** Look at your VM's private IP in the EC2 console: it is almost certainly a `172.31.x.x` address, and so is your partner's, because every AWS account's default network uses that same range. Two organizations with overlapping private addresses can't simply route to each other, so the tunnel gets its own small private subnet (`10.200.0.0/24`) that neither side uses for anything else.

![Both organizations' AWS networks use 172.31.0.0/16, and both VMs might even have the same private IP, 172.31.20.5. The tunnel uses its own subnet, 10.200.0.0/24, used by neither network: Peer A is 10.200.0.1 and Peer B is 10.200.0.2.](https://emenriquez.github.io/cs4345-network-labs/img/vpn-4-subnets.png)

*Figure 4: Both AWS networks use the same private range, so the tunnel gets its own subnet.*

## Part 5: Light the Tunnel

1. **Start the tunnel interface** (both partners):

   ```
   sudo wg-quick up wg0
   ```
2. **Test it:** ping your partner's **tunnel IP** (not their public IP). Press `Ctrl+C` to stop.
   - Peer A: `ping 10.200.0.2`
   - Peer B: `ping 10.200.0.1`

   Success looks like `64 bytes from 10.200.0.2: icmp_seq=1 ttl=64 time=...`. The very first reply can take a second while the two sides do their handshake.
3. **Check the status:**

   ```
   sudo wg show
   ```

   Under `peer:` you should see a `latest handshake` line and data in both directions, something like this (Peer A's view):

   ```
   peer: E3kULBHb29IdNhs+Dq5RP0q0zMpKXPB0JQfYL9bTDU8=
     endpoint: 198.51.100.7:51820
     allowed ips: 10.200.0.2/32
     latest handshake: 2 seconds ago
     transfer: 1.09 KiB received, 1.29 KiB sent
   ```

   If there is no "latest handshake" line, see **Troubleshooting** below.

If the ping works, you have built a Virtual Private Network across the cloud! You are talking over a private subnet (`10.200.0.0/24`) that only exists inside your tunnel, not on the physical internet.

### What just happened?

Your ping (and, in Part 6, your chat) never crosses the internet as it is. WireGuard encrypts each packet and wraps it inside a new UDP packet addressed to your partner's public IP. This is called **encapsulation**: a packet inside a packet.

![Peer B's chat packet, with IP header 10.200.0.2 to 10.200.0.1, TCP port 9999 and the text hello from Peer B, is encrypted and wrapped in a new packet with IP header 198.51.100.7 to 203.0.113.25 and UDP port 51820. The internet and the security group only see the outer headers; only Peer A's WireGuard can unwrap the inside.](https://emenriquez.github.io/cs4345-network-labs/img/vpn-5-encapsulation.png)

*Figure 5: A packet inside a packet. Outsiders only see two public IPs and UDP port 51820.*

## Part 6: Secure Channel (Netcat Chat)

A ping only proves the two sides can reach each other. Now let's send real messages through the tunnel with `nc` (netcat), a tool that opens a plain TCP connection and sends whatever you type.

1. Make sure netcat is installed (on both VMs; it usually is already):

   ```
   sudo apt install -y netcat-openbsd
   ```
2. **Peer A (listener) goes first** and waits for a connection on port 9999:

   ```
   nc -l -v 9999
   ```

   - `-l`: listen mode (act as the server)
   - `-v`: verbose (tell me when someone connects)
   - `9999`: the port number to listen on
3. **Peer B (talker)** connects to Peer A's **tunnel IP**:

   ```
   nc 10.200.0.1 9999
   ```
4. Type a message and press `Enter`: it appears on the other screen. It works in both directions. Press `Ctrl+C` to end the chat.

Notice that Peer A's screen says something like `Connection received on 10.200.0.2 51942`: the connection came from Peer B's tunnel IP, not from Peer B's public IP.

**Use the 10.200.x.x address!** If you tried Peer A's public IP instead, it wouldn't even connect: port 9999 is not open in the security group. And even if it were, your chat would cross the internet unencrypted, readable by anyone along the way.

![From the internet, UDP traffic to port 51820 passes Peer A's security group and WireGuard unwraps it into the chat on port 9999 through wg0. A direct TCP connection to port 9999 on the public IP is blocked by the security group because no rule allows it.](https://emenriquez.github.io/cs4345-network-labs/img/vpn-6-firewall.png)

*Figure 6: What Peer A's security group lets in.*

**Small detail:** did you notice you never opened port 9999 (or allowed ping) in the security group? You didn't need to: from the outside, all of that traffic is just encrypted UDP packets on port 51820, which you already allowed. Any port works inside the tunnel.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| `wg-quick up` fails with an error about a key | A `PASTE_..._HERE` placeholder is still in the file, or a key was pasted with extra spaces or missing its `=` at the end. Fix it with `sudo nano /etc/wireguard/wg0.conf`. |
| Ping gets no replies and `sudo wg show` has no "latest handshake" (often with `transfer: 0 B received`) | Your VM keeps trying to reach your partner, but nothing comes back. Check: (1) did **both** of you add the UDP 51820 rule and run `wg-quick up`? (2) is `Endpoint` your partner's **current** public IP (it changes every Start Lab)? (3) is `PublicKey` your **partner's** public key, not your own? |
| You changed `wg0.conf` | Restart the tunnel: `sudo wg-quick down wg0` then `sudo wg-quick up wg0` |
| Ping works but the chat doesn't connect | The listener must start first, and the talker must use the listener's **tunnel IP** and the same port (9999). |

## When You're Done

```
sudo wg-quick down wg0
```

Then stop your VM and click **End Lab** as usual. Your keys and `wg0.conf` stay on the VM, so you can bring the tunnel back later with `sudo wg-quick up wg0` (after updating `Endpoint` if your partner's IP changed).

**Want more?** Try the optional challenge **Join the Company Network** (a separate page in Brightspace): the whole class connects to your instructor's HQ server, and you reach each other's VMs through it.
