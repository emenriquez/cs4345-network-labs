---
title: "Lab: What is Actually Visible on the Network?"
parent: Labs and assignments
---

# Lab: What is Actually Visible on the Network?

Chapter 2 · due Sep 8 · 100 pts · capture files: [`telnet-cooked.pcap`](files/telnet-cooked.pcap), [`http_with_jpegs.pcap`](files/http_with_jpegs.pcap), [`sip-rtp-g711.pcap`](files/sip-rtp-g711.pcap), [`http-ethereal-trace-5.pcap`](files/http-ethereal-trace-5.pcap)

In this activity, we look at different types of traffic captured by Wireshark. You have already seen the metadata visible for each packet; today you get a sense of how the data itself is also visible.

**Submission:** Complete the sections below and submit responses to **both** the questions at the end of each section and the discussion questions at the end.

## 1) Reading Text (TCP Streams)

**File:** `telnet-cooked.pcap`

First, observe what it looks like at packet level. Clear your display filter. In the Packet List, find packets with tiny lengths (1 to 2 bytes). Telnet often sends keystrokes one character at a time, so reading it raw is like reading a novel through a keyhole.

Let Wireshark do the reassembly: right-click any TCP packet > **Follow** > **TCP Stream**. Skim the reconstructed conversation and find the login credentials.

**Q1.** Based on the TCP stream, what exact **username** and **password** were used?

## 2) Reconstructing Images (HTTP Objects)

**File:** `http_with_jpegs.pcap`

Filter for `http`. Find a packet labeled `JPEG JFIF image` and look at the Packet Bytes pane. JPEGs usually start with `FF D8`; these "magic bytes" advertise that something is an image.

Extract the image with **File > Export Objects > HTTP**. Find an entry with content type `image/jpeg`, then click "Preview" or "Save As" and open the file.

**Q2.** There are several images in this trace. Describe the images you reconstructed. What are the filenames shown in the export list?

## 3) Replaying Audio Streams (VoIP / RTP)

**File:** `sip-rtp-g711.pcap`

`rtp` entries contain the voice data. Click a packet and inspect the bytes. Each packet is a tiny slice of audio (often about 20 ms); one slice alone is useless, so you need the whole sequence.

Reconstruct the stream with **Telephony > VoIP Calls**, select the call, and click **Play Streams**.

**Q3.** Listen carefully. What is going on in the audio you extracted?

## 4) Encoding is not Encryption

**File:** `http-ethereal-trace-5.pcap`

This capture contains an authentication record encoded with Base64. It might look secret, but encoding is just a tool for interfacing data with systems, not encryption. Filter for `http.authbasic` and look at the **Authorization** header (a string like `XNlcjpwYXNzd29yZA`).

- Wireshark often decodes it automatically in Packet Details (`user:password`).
- You can also decode it with a tool such as https://www.base64decode.org/.

**Q4.** Copy the Base64 string from the header. What is the string, and what is the decoded **password**?

## Analysis and Reflection

Traffic over the Internet usually is not this bad. Consider the questions below and search to learn about the tools that mitigate this.

**Q5.** HTTP and Telnet handed you the content in plain text. If you captured your own traffic while searching on Google today, could an observer (ISP, attacker on your Wi-Fi, etc.) see the exact search terms you typed (for example "how to fix a flat tire")? Explain what is different from the Telnet example.

**Q6.** Even if the *content* of your web traffic is protected, your computer usually first has to learn the site's IP address. If someone is watching your network traffic, what part of that "find the IP address" step can reveal which websites you visit? Are there tools, similar to those in Q5, that can obscure this?

**Q7.** Below is a fabricated traffic session. Review the records and compile a mini-profile of the user:

- 1 to 3 things you think you can infer about the user
- Which parts of the traffic you used to make these inferences
- Who would care about this, and why they would want (even pay) to have it

Even though this is fabricated, it is a plausible capture of internet usage and only about 60 seconds long. Imagine spreading this out for a user (or a group of users) over days, weeks or months. What would that change about the information you can gather, even if the traffic itself is encrypted?

### Hypothetical user packet capture

Timestamps are relative to the start of the capture. Columns: No., Time, Source, Destination, Proto, Len, Info.

```
 1   0.000000 192.168.10.45  192.168.10.1    DHCP   342 DHCP Request - Transaction ID 0x3d1d
 2   0.012310 192.168.10.1   192.168.10.45   DHCP   370 DHCP ACK - Your IP: 192.168.10.45
 3   0.110922 192.168.10.45  224.0.0.251     MDNS   198 Standard query 0x0000 PTR _services._dns-sd._udp.local
 4   0.225104 192.168.10.45  1.1.1.1         DNS     86 Standard query 0x31a2 A api.spotify.com
 5   0.240991 1.1.1.1        192.168.10.45   DNS    102 Standard query response 0x31a2 A 35.186.224.25
 6   0.260114 192.168.10.45  35.186.224.25   TCP     74 51422 -> 443 [SYN] Seq=0 Win=64240
 7   0.281448 35.186.224.25  192.168.10.45   TCP     74 443 -> 51422 [SYN, ACK] Seq=0 Ack=1
 8   0.282001 192.168.10.45  35.186.224.25   TCP     66 51422 -> 443 [ACK] Seq=1 Ack=1
 9   0.300552 192.168.10.45  35.186.224.25   TLSv1.3 517 Client Hello
10   0.344913 35.186.224.25  192.168.10.45   TLSv1.3 1234 Server Hello, Encrypted Extensions
11   5.115004 192.168.10.45  1.1.1.1         DNS     92 Standard query 0x7d11 A www.koreanbapsang.com
12   5.130201 1.1.1.1        192.168.10.45   DNS    108 Standard query response 0x7d11 A 104.22.12.55
13   5.181333 192.168.10.45  104.22.12.55    TCP     74 51910 -> 443 [SYN]
14   5.200912 104.22.12.55   192.168.10.45   TCP     74 443 -> 51910 [SYN, ACK]
15   5.201401 192.168.10.45  104.22.12.55    TCP     66 51910 -> 443 [ACK]
16   5.215880 192.168.10.45  104.22.12.55    TLSv1.3 517 Client Hello
17   5.260114 104.22.12.55   192.168.10.45   TLSv1.3 1420 Server Hello, Encrypted Extensions
18  15.000102 192.168.10.45  1.1.1.1         DNS     90 Standard query 0xb2c1 A www.koreaboo.com
19  15.020550 1.1.1.1        192.168.10.45   DNS    112 Standard query response 0xb2c1 A 198.51.100.44
20  15.060440 192.168.10.45  198.51.100.44   TCP     74 52122 -> 443 [SYN]
21  15.082110 198.51.100.44  192.168.10.45   TCP     74 443 -> 52122 [SYN, ACK]
22  15.083001 192.168.10.45  198.51.100.44   TCP     66 52122 -> 443 [ACK]
23  15.101922 192.168.10.45  198.51.100.44   TLSv1.3 517 Client Hello
24  15.210772 198.51.100.44  192.168.10.45   TLSv1.3 1420 Server Hello, Encrypted Extensions
25  25.000102 192.168.10.45  1.1.1.1         DNS     88 Standard query 0xc9a2 A my.utrgv.edu
26  25.021733 1.1.1.1        192.168.10.45   DNS    104 Standard query response 0xc9a2 A 13.107.42.12
27  25.060440 192.168.10.45  13.107.42.12    TCP     74 51588 -> 443 [SYN]
28  25.082110 13.107.42.12   192.168.10.45   TCP     74 443 -> 51588 [SYN, ACK]
29  25.083001 192.168.10.45  13.107.42.12    TCP     66 51588 -> 443 [ACK]
30  25.101922 192.168.10.45  13.107.42.12    TLSv1.3 517 Client Hello
31  32.440118 192.168.10.45  1.1.1.1         DNS     92 Standard query 0x1c44 A login.microsoftonline.com
32  32.460550 1.1.1.1        192.168.10.45   DNS    120 Standard query response 0x1c44 A 20.190.128.25
33  32.520332 192.168.10.45  20.190.128.25   TCP     74 51640 -> 443 [SYN]
34  32.541900 20.190.128.25  192.168.10.45   TCP     74 443 -> 51640 [SYN, ACK]
35  32.542320 192.168.10.45  20.190.128.25   TLSv1.3 517 Client Hello
36  45.102900 192.168.10.45  74.125.250.129  STUN   210 Binding Request
37  45.141201 74.125.250.129 192.168.10.45   STUN   242 Binding Success Response
```
