---
title: "Lab: Subnet Twins"
parent: "Labs and assignments"
---

# Lab: Subnet Twins

Chapter 4/5 · in-class pair activity (about 75 minutes) · needs an AWS Academy Learner Lab VM per student

Last week we worked out subnets on paper. Today we do it on two real machines: your AWS VM and your partner's. You will read your VM's address and prefix length straight off its network interface, compute its subnet by hand and check your answer against both Linux and the AWS console, find out why your partner's private address is unreachable even when the math says you are neighbors, and then use CIDR notation the way network admins use it every day: as a firewall rule that lets in exactly one host, or exactly half of a /24.

**Work in pairs.** Each of you runs the commands on your own VM and your own laptop; you only share the numbers. If there is an odd number of students, make one group of three and have the third person pair up with either partner for Parts 3 and 4.

**Submission (each student uploads their own):** One file (PDF or Word) to the **Subnet Twins** assignment on Brightspace with:

1. A screenshot of the four commands from Part 1 and their output
2. Your completed table (both the Me and Partner columns), with your partner's name
3. Two screenshots from Part 3: the failed `ping` to your partner's public address and the successful one
4. One screenshot from Part 4: either your `curl` output or your server's log line showing the client's address
5. Your answers to Q1 - Q9

**How to read the commands below:** all addresses in this handout are examples. Use the real values from your table.

- **Your VM** (shown in red in the Brightspace version). 203.0.113.25 is its public IPv4 address (EC2 → Instances; it changes every time you Start Lab). 172.31.23.45/20 is its private IPv4 address and prefix length, as `ip addr` prints it.
- **Your partner's VM** (blue): public 198.51.100.77, private 172.31.37.210/20.
- **Your partner's laptop** (green) as the internet sees it: 192.0.2.140.

### Before we start (about 10 minutes, mostly waiting)

1. Find a partner and exchange names.
2. Both of you: **Start Lab**, wait for green, then click **AWS** → EC2 → Instances and copy your VM's current **Public IPv4 address**. Keep this console tab open, you will be back several times.
3. SSH to your VM from a terminal on your own computer:

   ```
   ssh -i ~/.ssh/labsuser.pem ubuntu@203.0.113.25
   ```

   (Windows PowerShell: `ssh -i $HOME\.ssh\labsuser.pem ubuntu@203.0.113.25`. If you already set up the `networks-vm` alias, update its `HostName` and use `ssh networks-vm`.)
4. Keep two windows side by side: the terminal connected to your VM, and the browser with the EC2 console.

## The table

You will fill this in as you go. Everything in the Me column comes from your own VM and laptop; everything in the Partner column you get by asking your partner. Copy it into your submission.

|  | Me | Partner |
| --- | --- | --- |
| Name |  |  |
| VM private IPv4 address / prefix length (Part 1, `ip addr`) |  |  |
| Subnet mask (dotted decimal) (computed) |  |  |
| Network address (computed) |  |  |
| Broadcast address (computed, then check `brd`) |  |  |
| Default gateway (Part 1, `ip route`) |  |  |
| VM public IPv4 address (Part 1, `curl`) |  |  |
| Subnet CIDR according to AWS (Part 2, VPC console) |  |  |
| Available IPv4 addresses according to AWS (Part 2) |  |  |
| Laptop public IPv4 address (Part 4, `curl` on your laptop) |  |  |

### Part 1 - What your VM knows about itself (10 minutes)

Run these on your VM and take **one screenshot** that shows all four commands and their output:

```
hostname
ip -4 addr show
ip route
curl -s https://checkip.amazonaws.com
```

`ip -4 addr show` lists the IPv4 addresses on each network interface. Ignore `lo` (the loopback interface, always 127.0.0.1) and look at the other one (usually called `ens5`). The line you want looks like

```
inet 172.31.23.45/20 metric 100 brd 172.31.31.255 scope global dynamic ens5
```

Everything you need for the first rows of the table is in this one line and in the `default via ...` line of `ip route`. The `curl` command asks a server on the internet "what address did my request come from?"

Fill in the first seven rows of the **Me** column. Compute the mask, network address and broadcast address **by hand** from the address and prefix length, the way you did on the worksheet. Only then compare your broadcast address with what Linux printed after `brd`.

**Q1.** Show your work for the subnet mask, network address and broadcast address of your VM's subnet, and give the number of usable host addresses the textbook formula (2h − 2) predicts for this prefix length. Did your broadcast address match `brd`? Then look at the default gateway: which address in the subnet did AWS choose for it, and why is that a sensible convention?

**Q2.** Your public address (from `curl`) does not appear anywhere in the output of `ip addr`. Your VM does not know it has one. Where does that address actually "live", and what has to happen to a packet on its way from your VM to the internet so that it appears to come from the public address? (Think back to the NAT activity in Packet Tracer.)

**Complete:** The first seven rows of the Me column are filled in, and you have the Part 1 screenshot.

### Part 2 - Compare with your partner (15 minutes)

1. Swap numbers with your partner and fill in the first seven rows of the **Partner** column.
2. Decide **on paper first**: are your two VMs in the same subnet? AND each private address with your subnet mask and compare the two results. Write down a prediction: will a `ping` from your VM to your partner's *private* address get a reply?
3. Test it from your VM (the `-c 4` sends four pings and then stops):

   ```
   ping -c 4 172.31.37.210
   ```
4. Now check your subnet math against AWS. In the EC2 console, select your VM, open the **Networking** tab and click the **Subnet ID** link. The VPC console opens and shows your subnet's **IPv4 CIDR** and its **Available IPv4 addresses**. Put both in the table (and ask your partner for theirs).
5. One more address worth knowing about. On your VM, run

   ```
   resolvectl dns
   ```

   This shows the DNS server your VM sends its name lookups to. Look for that address in your `ip route` output too: it usually has a line of its own.

**Q3.** Are your two VMs in the same subnet according to the math? Show the AND for both addresses (binary for the octet where the mask ends is enough). Did the ping to your partner's private address work? Was your prediction right?

**Q4.** The ping to your partner's private address fails for every pair in the room, even for pairs whose math says "same subnet". Explain why, using the words *private address* and *account* (or *VPC*). The first two octets, 172.31, should ring a bell from the private address ranges. What would have to change for that ping to succeed?

**Q5.** AWS reports some number of *available* addresses for your subnet. The textbook formula from Q1 gives a different (larger) number. Account for **every** missing address. Hints: the gateway from `ip route`, the DNS server from `resolvectl dns` (is it inside your subnet? look at `ip route` again), one address AWS keeps "for future use", and don't forget who is using the subnet right now.

**Complete:** The Partner column is filled in through the AWS rows, and the ping to the private address failed (that is the expected result).

### Part 3 - Reach your partner the public way: CIDR as a firewall rule (15 minutes)

Your partner's VM is on the internet. You can see its public address in your table. When you created your VM you checked "Allow SSH traffic from Anywhere", so it is reachable from every host on the internet, right? Predict first, then test:

```
ping -c 4 198.51.100.77
```

Take a screenshot of the result.

Each VM is protected by a **security group**: a list of rules describing which traffic is allowed in. Now each of you opens the door for the other, and for nobody else. You edit **your** security group and put in **your partner's** address:

1. In the EC2 console, select your VM, open the **Security** tab, and click the security group name (something like `launch-wizard-1`).
2. Click **Edit inbound rules**, then **Add rule**.
3. **Type:** `All ICMP - IPv4`. **Source:** `Custom`, and type your partner's VM public address followed by `/32`, for example `198.51.100.77/32`. In the Description box, type your partner's name.
4. **Save rules.** The change takes effect within a few seconds. Tell your partner you are done, and wait until they are done too.
5. Ping your partner's public address again (take a screenshot of the replies).

Now play with the prefix length. A /25 splits a /24 into two halves: `.0` to `.127` and `.128` to `.255`.

6. Work out the **/25 that does NOT contain** your partner's address. Edit your ICMP rule and change the source to that /25. Save, wait about ten seconds, and have your partner run `ping -c 4` to you again. (Always start a fresh `ping -c 4` after a rule change; don't judge from a ping that is still running.)
7. Change the source to the **/25 that DOES contain** your partner's address. Save, wait, test again.
8. Set the source back to your partner's `/32`.

**Q6.** Why did the first ping fail, even though your partner's VM was created with "Allow SSH traffic from Anywhere"? What exactly does that rule allow, and what happens to a packet that no rule in the security group allows? Compare the symptom you saw with Q4 of the AWS Cloud VM lab.

**Q7.** Write out the two /25 blocks you tried as *network address/25* plus the range of addresses each one covers, say which one contains your partner's VM, and report what happened with each. Then count: how many different source addresses could ping you under the /32 rule, the /25 rule, and a /24 rule? (Careful: a firewall rule is a pattern to match addresses against, not a subnet you are assigning hosts to. Does the "minus 2" from Q1 apply here?)

**Complete:** You have both ping screenshots, and your ICMP rule is back to your partner's /32.

### Part 4 - Bonus round: a web server that only your partner's laptop can reach (20 minutes)

Decide who is **A** (runs the server) and who is **B** (the client). Swap roles afterwards if there is time.

1. **Both of you**, in a terminal on your own **laptop** (not the VM), find your laptop's public address and put it in the last row of the table:
   - Mac/Linux: `curl -s https://checkip.amazonaws.com`
   - Windows PowerShell: `curl.exe -s https://checkip.amazonaws.com` (the `.exe` matters; without it PowerShell runs a different command)Compare the two laptops' public addresses. You are sitting in the same room on the same Wi-Fi: are they the same or different? Also look at the address your laptop has *on the Wi-Fi* (`ipconfig` on Windows, `ifconfig` or `ip addr` on Mac/Linux). Is that the same address?
2. **A**, on your VM, create a file and serve your home directory on port 8000 (leave this running):

   ```
   echo "hello from $(hostname)" > hello.txt
   python3 -m http.server 8000
   ```
3. **B**, on your laptop, fetch the file from A's VM (`-m 5` tells curl to give up after 5 seconds; Windows: `curl.exe`):

   ```
   curl -s -m 5 http://198.51.100.77:8000/hello.txt
   ```

   It fails: nothing comes back. (Use A's VM public address: from B's point of view that is the partner's VM.)
4. **A**, add a rule to your security group, like in Part 3: **Type:** `Custom TCP`, **Port range:** `8000`, **Source:** `Custom`, **B's laptop** public address with `/32`, for example `192.0.2.140/32`. Save.
5. **B**, run the `curl` again. You should get `hello from ip-172-31-...`. **A**, look at your server's terminal: it logged the request, including the address it came from. Take a screenshot (either of you).
6. **A**, now try the same `curl` from your *own* laptop, with your own VM's address (`http://203.0.113.25:8000/hello.txt`). Your rule only names B's laptop. Does it work? Write down what happened.
7. **A**, press `Ctrl+C` to stop the server.

**Q8.** The port 8000 rule names exactly one address with /32. (a) Which address did A's server log show for B's request: B's Wi-Fi address or B's public address? Why? (b) Did A's own laptop get through? Whatever happened, explain it using the word *NAT*. In the end, what does a /32 in a firewall rule identify: one device, or one address?

### Part 5 - Clean up (5 minutes)

1. **A:** edit your inbound rules and **Delete** the port 8000 rule, then Save. (Both of you may leave the ICMP /32 rule for your partner; it is harmless.)
2. Type `exit` to leave your SSH session.
3. EC2 → Instances → **Instance state → Stop instance**, then **End Lab** on the Learner Lab page.

## Looking ahead: who has been knocking?

Before you shut down, run this on your VM. It counts how many times, since the VM booted, someone tried to log in over SSH with a username that does not exist on your machine, and shows the last few attempts:

```
sudo journalctl -u ssh -b | grep -c "Invalid user"
sudo journalctl -u ssh -b | grep "Invalid user" | tail -n 5
```

If the count is zero, your VM has not been up long enough yet; try again right before you stop it.

**Q9.** Port 22 on your VM has been open to `0.0.0.0/0` since the day you created it: every host on the internet is *allowed* to connect to it, and some have been trying. How many attempts did you count, and from what kind of addresses (same network as you, or all over the place)? Nobody got in. What protected your VM, given that the firewall rule let them all through? One sentence on the difference between a firewall rule and authentication. (Next time: SSH keys and config, where we look at exactly that protection and make it work for you and your partner.)

**Quick reference**

|  |  |  |
| --- | --- | --- |
| `/32` | 255.255.255.255 | 1 address |
| `/25` | 255.255.255.128 | 128 addresses (half of a /24) |
| `/24` | 255.255.255.0 | 256 addresses |
| `/20` | 255.255.240.0 | 4096 addresses (16 /24s) |
| `/16` | 255.255.0.0 | 65536 addresses |
