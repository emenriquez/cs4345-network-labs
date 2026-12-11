---
title: "SSH tools"
parent: Chapters
nav_order: 7
---

# SSH Workflow: Alias, VS Code, tmux and File Copying

Chapter 3 module, "SSH Tools" page.

Today we set up a nicer way to work on our AWS VM: an SSH alias, VS Code connected over SSH, `tmux` to keep programs running when we disconnect, and copying files back and forth. VM resources are in the AWS Academy course (awsacademy.instructure.com), under "Launch AWS Academy Learner Lab" in Modules.

**How to read the commands below:**

- `203.0.113.25` is your VM's current Public IPv4 address. This is only an example: use yours (EC2 > Instances). It changes every time you Start Lab.
- `networks-vm` is the nickname (alias) you give your VM. It can be anything (`myvm`, `aws`, ...) and does not have to match the EC2 instance name. Use the same name everywhere.

**Before we start:** Start Lab, wait for green, and copy your VM's current Public IPv4 address from EC2 > Instances.

## Part 1: SSH alias

- In VS Code, install the extension **Remote - SSH** (by Microsoft).
- Press `Ctrl+Shift+P` (Mac: `Cmd+Shift+P`), choose **Remote-SSH: Open SSH Configuration File...**, and pick the one in your user folder (it ends in `.ssh/config` or `.ssh\config`).
- Add this and save:

```
Host networks-vm
    HostName 203.0.113.25
    User ubuntu
    IdentityFile ~/.ssh/labsuser.pem
    HostKeyAlias networks-vm
```

- Test it in a terminal on your computer (type `yes` the first time):

```
ssh networks-vm
```

`HostKeyAlias` makes `ssh` remember your VM's fingerprint under the name `networks-vm` instead of under its IP, so it stops asking every time the IP changes.

**Every time you Start Lab:** update the `HostName` line with the new IP.

## Part 2: Give the VM some swap (one time only)

VS Code runs a helper program on the VM that wants more than the 1 GB of RAM a t3.micro has. Still in your SSH session from Part 1:

```
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -h
exit
```

## Part 3: VS Code over SSH

- `Ctrl+Shift+P`, then **Remote-SSH: Connect to Host...** and choose `networks-vm` (choose **Linux** if asked). The first connection takes a minute.
- Check the bottom-left corner: **SSH: networks-vm**. Then **File > Open Folder** and open `/home/ubuntu/`.
- Create `hello.py` containing `print("hello from AWS")`, then open **Terminal > New Terminal** (this terminal runs on the VM) and run:

```
python3 hello.py
hostname
```

- Start a tiny web server on the VM:

```
python3 -m http.server 8000
```

VS Code pops up **Open in Browser**, and `http://localhost:8000` on your laptop shows the VM's files. Look at the **Ports** tab: VS Code made an SSH local port forward for you (like `ssh -L`). Stop the server with `Ctrl+C`.

## Part 4: tmux, keep it running after you disconnect

- In a terminal on your computer, connect and start a tmux session called `lab`:

```
ssh networks-vm
tmux new -s lab
```

(If `tmux` is not found: `sudo apt install -y tmux`.)

- Start something that runs for a while:

```
for i in $(seq 1 600); do echo "tick $i"; sleep 1; done
```

- Detach: press `Ctrl+b`, let go, then press `d`. Then `exit` to disconnect from the VM.
- Wait a bit, reconnect and re-attach (it kept counting while you were gone):

```
ssh networks-vm
tmux ls
tmux attach -t lab
```

| Keys | Action |
|---|---|
| `Ctrl+b` then `d` | detach (session keeps running) |
| `Ctrl+b` then `%` | split the window left/right |
| `Ctrl+b` then arrow key | move between panes |
| `Ctrl+c`, then `exit` | stop the program, close the pane/session |

## Part 5: Copy files

Run these on **your computer**, not on the VM. First make a folder `demo` with a file `notes.txt` in it.

- `scp`, copy a file up and back down:

```
scp demo/notes.txt networks-vm:~/
scp networks-vm:~/hello.py hello_from_vm.py
```

- Copy a whole folder:

```
scp -r demo networks-vm:~/
```

- `rsync` (Mac/Linux only; Windows does not include it), sync a folder and run it twice:

```
rsync -av demo/ networks-vm:~/demo/
rsync -av demo/ networks-vm:~/demo/
```

The second time nothing is sent: `rsync` only copies what changed. Edit `notes.txt`, run it again, and only that file goes up.

All of these (`ssh`, VS Code, `scp`, `rsync`) use the same alias, key and port 22: they are all just SSH underneath.

## Reflection: what can someone learn from your traffic?

Below is a fabricated traffic session, as someone watching your network (your ISP, an attacker on your Wi-Fi, etc.) would see it. Review the records and compile a mini-profile of the user:

- 1 to 3 things you think you can infer about the user
- Which parts of the traffic you used to make these inferences
- Who would care about this, and why they would want (even pay) to have it

Even though this is fabricated, it is a plausible capture of internet usage and only about 60 seconds long. Imagine spreading this out for a user (or a group of users) over days, weeks or months. What would that change about the information you can gather, even if the traffic itself is encrypted?

**Capture 1** (user's traffic with no tunnel): identical to the 37-record capture in [data-visibility.md](../labs/data-visibility.md) (Q7). Reuse it rather than duplicating.

**Capture 2** (collapsed "Click to show" section on the page): the same 60 seconds, but all of the user's traffic goes through an encrypted SSH tunnel to their VM.

Same user, same activity. In class, `ssh -D` only sent Firefox through the tunnel. Here, imagine **every** app on the computer (browser, Spotify, video calls, ...) sends its traffic through an encrypted SSH tunnel to the VM at 203.0.113.25, the way a VPN would (VPNs are covered later). In Brightspace, rows 4 onward are shown green (inside the SSH tunnel); rows 1 to 3 are white: the laptop joining the local Wi-Fi network, which happens before any tunnel exists and never leaves the local network, so no tunnel or VPN can hide it.

```
 1   0.000000 192.168.10.45  192.168.10.1    DHCP   342 DHCP Request - Transaction ID 0x3d1d
 2   0.012310 192.168.10.1   192.168.10.45   DHCP   370 DHCP ACK - Your IP: 192.168.10.45
 3   0.110922 192.168.10.45  224.0.0.251     MDNS   198 Standard query 0x0000 PTR _services._dns-sd._udp.local
 4   0.150210 192.168.10.45  203.0.113.25    TCP     74 52010 -> 22 [SYN] Seq=0 Win=64240
 5   0.177642 203.0.113.25   192.168.10.45   TCP     74 22 -> 52010 [SYN, ACK] Seq=0 Ack=1
 6   0.178081 192.168.10.45  203.0.113.25    TCP     66 52010 -> 22 [ACK] Seq=1 Ack=1
 7   0.186300 192.168.10.45  203.0.113.25    SSHv2   87 Client: Protocol (SSH-2.0-OpenSSH_9.9)
 8   0.218974 203.0.113.25   192.168.10.45   SSHv2  107 Server: Protocol (SSH-2.0-OpenSSH_10.0 Ubuntu)
 9   0.219750 192.168.10.45  203.0.113.25    SSHv2 1578 Client: Key Exchange Init
10   0.247435 203.0.113.25   192.168.10.45   SSHv2 1146 Server: Key Exchange Init
11   0.256961 192.168.10.45  203.0.113.25    SSHv2 1274 Client: Diffie-Hellman Key Exchange Init
12   0.291092 203.0.113.25   192.168.10.45   SSHv2 1590 Server: Diffie-Hellman Key Exchange Reply, New Keys
13   0.296208 192.168.10.45  203.0.113.25    SSHv2   82 Client: New Keys
14   0.336532 192.168.10.45  203.0.113.25    SSHv2  110 Client: Encrypted packet (len=44)
15   0.367820 203.0.113.25   192.168.10.45   SSHv2  110 Server: Encrypted packet (len=44)
16   0.376108 192.168.10.45  203.0.113.25    SSHv2  638 Client: Encrypted packet (len=572)
17   0.414994 203.0.113.25   192.168.10.45   SSHv2  118 Server: Encrypted packet (len=52)
18   0.452310 192.168.10.45  203.0.113.25    SSHv2  162 Client: Encrypted packet (len=96)
19   0.481022 203.0.113.25   192.168.10.45   SSHv2  178 Server: Encrypted packet (len=112)
20   0.502114 192.168.10.45  203.0.113.25    SSHv2  650 Client: Encrypted packet (len=584)
21   0.561930 203.0.113.25   192.168.10.45   SSHv2 1370 Server: Encrypted packet (len=1304)
22   5.115230 192.168.10.45  203.0.113.25    SSHv2  210 Client: Encrypted packet (len=144)
23   5.241874 203.0.113.25   192.168.10.45   SSHv2 1514 Server: Encrypted packet (len=1448)
24   5.242100 203.0.113.25   192.168.10.45   SSHv2 1514 Server: Encrypted packet (len=1448)
25   5.242990 192.168.10.45  203.0.113.25    TCP     66 52010 -> 22 [ACK]
26  15.000440 192.168.10.45  203.0.113.25    SSHv2  214 Client: Encrypted packet (len=148)
27  15.211301 203.0.113.25   192.168.10.45   SSHv2 1514 Server: Encrypted packet (len=1448)
28  15.211800 203.0.113.25   192.168.10.45   SSHv2  980 Server: Encrypted packet (len=914)
29  25.000530 192.168.10.45  203.0.113.25    SSHv2  206 Client: Encrypted packet (len=140)
30  25.140221 203.0.113.25   192.168.10.45   SSHv2 1514 Server: Encrypted packet (len=1448)
31  32.440500 192.168.10.45  203.0.113.25    SSHv2  218 Client: Encrypted packet (len=152)
32  32.601200 203.0.113.25   192.168.10.45   SSHv2 1514 Server: Encrypted packet (len=1448)
33  45.103310 192.168.10.45  203.0.113.25    SSHv2  290 Client: Encrypted packet (len=224)
34  45.142876 203.0.113.25   192.168.10.45   SSHv2  322 Server: Encrypted packet (len=256)
```

**Think about it:**

- Redo your mini-profile using only this capture. What can the observer still infer about the user, and from which records?
- Now you are the campus network admin, and you see this capture: one laptop sending all of its traffic to a single cloud server on port 22. What could you do about it? If you blocked port 22, what port might the student move their tunnel to so it blends in with normal traffic, and why that one?
