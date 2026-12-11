---
title: "Geolocation and CDN"
parent: Labs and assignments
nav_order: 7
---

# Lab: Geolocation and CDN

Chapter 2 · due Oct 6 · 100 pts · worksheet: [`Networks4345_GeolocationAndCDN.pdf`](files/Networks4345_GeolocationAndCDN.pdf)

In this lab, we use the speed of light to map the physical geography of the internet. We use either **ping.pe** or **globalping.io** to launch probes from around the world.

## Part 1: Calibrate Your "Light Ruler"

Rule of thumb: light in fiber optics takes about **1 ms** to travel **~50 miles** (round trip).

**Step A: Local baseline.** In a terminal run `ping 8.8.8.8`.

- Your result: ____ ms
- Estimated distance to server: ____ miles

Your latency can be affected by several factors, so this distance is likely to be incorrect. To account for bias, we use an online tool for pinging.

**Step B: Global comparison.** Go to https://globalping.io. Enter `8.8.8.8` as the target. Set "Limit" to `2`. Set the locations to **London** and **Tokyo** (start typing the name to select from the list; separate multiple selections with commas). Run the test.

- Latency from London: ____ ms
- Latency from Tokyo: ____ ms

## Part 2: Finding Fixed Locations (Unicast)

Most computers exist in only one physical place. Use globalping.io with "World" as the location and raise the limit to about 5 or 10 for more locations. Alternatively (globalping has hourly credit limits) use ping.pe and type `ping a.b.c.d`; it pings from many locations.

For each target, fill in a table with columns *Probe location, Latency (ms), Distance to server (miles)*, using USA (New York), Europe (London), and two more locations of your choice.

| Target | Address | Questions |
|---|---|---|
| 1: Physics server | `188.184.67.127` | Fastest probe? Slowest probe? Where is this server physically located? |
| 2: University server | `150.31.244.160` | Fastest probe? Slowest probe? Where is this server physically located? |
| 3: DNS server | `84.200.69.80` | Fastest probe? Slowest probe? Where is this server physically located? |

## Part 3: Finding the Anycast Identity

Target: `8.8.8.8` (Google DNS). Alternatively `1.1.1.1` (Cloudflare DNS).

Run a ping from "World" with at least 6 probes. Fill in a table with USA (New York), Europe (London), Australia, Japan, and Brazil (columns: probe location, latency, distance).

Look at your results from Parts 1 and 2. Does the light have enough time to travel between these continents in the time you see here? **Where is this server physically located?**

## Part 4: The IceCube Observatory

Target: `icecube.wisc.edu`. The IceCube Neutrino Detector is located at the South Pole.

Run a **traceroute** from "USA (New York)".

- Latency result: ____ ms
- Final hop name: ____

Did your packet actually travel to Antarctica? Where is the server that hosts this website actually sitting?

## Discussion Questions

**Q1.** If you were building a high-frequency trading system in New York and needed to execute trades in London, what is the **absolute minimum theoretical latency** you could achieve? (Hint: the distance is ~3,500 miles.) Why can't we just buy a faster router to lower this number?

**Q2.** Why would Google (Part 3) use Anycast, while CERN (Part 2) uses Unicast? Think about the purpose of the data. CERN is a particle physics research institution hosting measurement and other scientific data, while Google is a company providing various services (in this case, DNS).

