---
title: "SSH 3: Reverse Tunneling"
parent: "Labs and assignments"
nav_order: 17
---

# Lab: SSH 3, Reverse Tunneling

In this activity you will create a secure tunnel from your laptop, through your AWS VM, to the public internet. In doing so, you'll simulate a real-world scenario: exposing a service (like a dev web server) from behind a firewall, in your case the campus Wi-Fi or your home router, neither of which lets the internet connect *in* to your laptop. This is called **remote port forwarding**, also known as reverse tunneling, and it is the mirror image of the local forwarding you did last time.

**Submission:** Upload one file (PDF or Word) to Brightspace with:

1. A screenshot of your web server's page at `http://localhost:5002` on your laptop (Part 1).
2. A screenshot of your VM terminal after `curl http://localhost:6006` (Part 3).
3. A screenshot of a browser on **another device** (your phone, Wi-Fi off) showing your laptop's page at `http://VM-IP:6006` (Part 4).
4. The `ssh` command you used, and the two lines `ss -tln | grep 6006` printed before and after Part 4.
5. A short reflection (2-3 sentences): what is reverse tunneling, and why might you use it in the real world?
6. **Bonus (Part 6, optional):** the screenshot(s) from whichever bonus you did, and your answer to the bonus question.

**How to read the commands below:** networks-vm is your alias for the VM. 203.0.113.25 stands for your VM's *current* public IP (use yours). Commands marked *(VM)* run inside an SSH session on the VM; commands marked *(laptop)* run in a terminal on your own computer (Windows: PowerShell, Mac/Linux: Terminal).

---

### Before you start - get your VM running (the every-session routine)

1. Go to AWS Academy at [awsacademy.instructure.com](https://awsacademy.instructure.com) (its own Canvas site, separate from our Brightspace course) and log in. Open our Learner Lab course (**AWS Academy Learner Lab [187061]**), go to **Modules** and click **Launch AWS Academy Learner Lab**. This is **Tab 1**, the Learner Lab page.
2. Click **Start Lab** and wait for the circle next to **AWS** to turn green. (**Never click Reset**, it wipes your whole AWS account, VM included.)
3. Click **AWS** to open the AWS Console in a new tab (**Tab 2**; allow pop-ups if nothing happens). Check that the region in the top-right corner says **N. Virginia**, then go to **EC2 → Instances**, select `networks-vm` and copy its **Public IPv4 address**. It is new every time you Start Lab, and today you will also need it on your phone.
4. Put today's address on the `HostName` line of your SSH config file (Mac/Linux: `nano ~/.ssh/config`; Windows: in VS Code, `Ctrl+Shift+P` → **Remote-SSH: Open SSH Configuration File...**).
5. Test it *(laptop)*: `ssh networks-vm`, then `exit`.

---

### Part 1: Set up your local web server

Start a small web server on your own laptop. This gives us something to expose: it's a stand-in for a developer dashboard, an admin panel, or a prototype app.

1. Make a folder called `mysite` somewhere easy to find, and inside it create a file `index.html` (VS Code is fine) containing one line, with your own name in it:

   ```
   <h1>Hello from YourName's laptop!</h1>
   ```
2. Open a terminal *(laptop)*, `cd` into `mysite`, and start Python's built-in web server there. Nothing to install: it comes with Python.
   - Mac/Linux: `python3 -m http.server 5002 --bind 127.0.0.1`
   - Windows: `python -m http.server 5002 --bind 127.0.0.1` (if `python` opens the Microsoft Store instead, use `py`)It prints `Serving HTTP on 127.0.0.1 port 5002 ...` and then waits. Call this **terminal 1**; it will log one line for every request it serves, so keep it where you can see it.
3. Visit <http://localhost:5002> in your browser. You should see your greeting, and terminal 1 should log a `GET /`. That's screenshot 1.

**Why `--bind 127.0.0.1`?** This tells the server to listen on your laptop's loopback address *only*. Nobody else on the Wi-Fi can reach it, let alone the internet, which couldn't get past the campus firewall or your home router anyway. Two walls, just like your Flask app on the VM last time, and we are not going to open either of them. Hold on to that thought.

*(If you still have Flask on your laptop and would rather use last lab's hello app, go ahead, as long as it listens on port 5002.)*

---

### Part 2: Create a tunnel from your VM to your local server

Last time, `-L` opened a listening port on your **laptop** and delivered whatever arrived there to the **VM's** side. `-R` is the same tunnel pointed the other way: it opens a listening port on the **VM** and delivers whatever arrives there to your **laptop's** side. Any request that hits port 6006 on the VM will come down the SSH connection and be handed to your server on port 5002.

The shape of the command:

```
ssh -R <port on the VM>:<destination, as seen from your laptop>:<its port> remoteUsername@remoteIP
```

1. Open a second terminal *(laptop)*, **terminal 2**, and run:

   ```
   ssh -R 6006:127.0.0.1:5002networks-vm
   ```

   You land at the usual `ubuntu@ip-...` prompt. The tunnel exists for as long as this session is open, and you can use the prompt normally in the meantime. (As with `-L`, add `-N` if you want a tunnel with no shell attached.)

Notice `127.0.0.1` in the middle. With `-L`, the destination was resolved by the *VM*, because the VM made the final connection. With `-R` it is the other way around: your laptop's `ssh` makes the final connection, so `127.0.0.1` means *your laptop's* loopback address, which is exactly where your server is listening, on an address nobody else can reach. You could put any address your laptop can reach in that spot instead: a Raspberry Pi on your home network, a printer, a second PC. The tunnel can expose anything your laptop can see.

**Why the number and not the name `localhost`?** Because the name has *two* answers, `127.0.0.1` (IPv4) and `::1` (IPv6), and your server is listening on only the first. On Windows, `ssh` tries `::1`, finds nothing there, and gives up, so the VM gets an empty answer (`curl: (52) Empty reply from server`). Writing the address skips name resolution entirely and works everywhere. Keep this one in your pocket: "it works with the address but not with the name" is a classic IPv4-vs-IPv6 symptom.

Your VM is now acting like a remote-controlled socket. Traffic to port 6006 on the VM is quietly sent down the SSH connection to your laptop.

---

### Part 3: Test the tunnel from the VM

Now confirm that the VM can reach your laptop's server through the tunnel. Terminal 2 is already a shell on the VM, so use it.

1. First look at what the tunnel created *(VM)*:

   ```
   ss -tln | grep 6006
   ```

   You should see something like:

   ```
   LISTEN 0      128        127.0.0.1:6006       0.0.0.0:*
   LISTEN 0      128            [::1]:6006          [::]:*
   ```

   The VM's SSH server is listening on port 6006, but only on the VM's *loopback* address. Keep this output for your submission; it is about to change.
2. Now ask for the page *(VM)*:

   ```
   curl http://localhost:6006
   ```
3. If all is well, you get back `<h1>Hello from YourName's laptop!</h1>`, and terminal 1 on your laptop logs the request. That's screenshot 2.

**Checkpoint:** If you've reached this step, your VM can see your laptop through the tunnel, even though your laptop is behind a firewall that allows nothing in. You've built a private remote-control channel between cloud and laptop.

---

### Part 4: Make it public

Finally, you will turn your VM into a public front door for your laptop. After this, *anyone* with your VM's IP can see what's running on your laptop. Two things stand in the way: the security group only allows port 22, and, as you just saw, the SSH server only bound the tunnel to the VM's loopback address. Open both.

1. **Open port 6006 in your security group** (Tab 2):
   - EC2 → Instances → select `networks-vm` → **Security** tab → click the security group link (`sg-...`).
   - **Edit inbound rules** → **Add rule**: Type **Custom TCP**, Port range **6006**, Source **Anywhere-IPv4** (0.0.0.0/0) → **Save rules**.
   - You now have two rules: 22 and 6006. Note the warning AWS gives you about 0.0.0.0/0; today it is the point.
2. **Tell the SSH server it may bind tunnels to all addresses.** By default `sshd` binds every `-R` port to `127.0.0.1`, precisely so that a tunnel cannot expose something to the whole internet by accident. The setting is `GatewayPorts`, and we change it the way we learned in the SSH Keys lab, with a drop-in file rather than by editing `sshd_config` itself *(VM)*:

   ```
   echo "GatewayPorts yes" | sudo tee /etc/ssh/sshd_config.d/60-gatewayports.conf
   sudo sshd -T | grep -i gatewayports
   sudo systemctl restart ssh
   ```

   The second command must print `gatewayports yes` before you restart.
3. **Re-open the tunnel.** Your tunnel was created under the old setting and is still bound to loopback; restarting `sshd` doesn't change existing tunnels. In terminal 2, type `exit`, then run the Part 2 command again:

   ```
   ssh -R 6006:127.0.0.1:5002networks-vm
   ```

   Then check again *(VM)*:

   ```
   ss -tln | grep 6006
   ```

   ```
   LISTEN 0      128          0.0.0.0:6006       0.0.0.0:*
   LISTEN 0      128             [::]:6006          [::]:*
   ```

   `0.0.0.0` means "every address this machine has", including its public one. This is the second line for your submission.
4. **Test from a browser on a different device.** Take your phone, turn **Wi-Fi off** so it is on a completely different network, and go to:

   ```
   http://203.0.113.25:6006
   ```

   (Type the `http://` yourself: some phone browsers quietly try `https` first, and there is no `https` here.) Your laptop's greeting appears on your phone, and terminal 1 logs the request. That's screenshot 3. It works from your laptop's own browser too, and from any classmate's.

If it loads, congrats! You've just securely exposed a web app running on your laptop to the world, without opening a single port on your laptop or the campus network. Trace the path: phone → internet → your VM, port 6006 → `sshd` → *backwards down the SSH connection you opened* → `ssh` on your laptop → `localhost:5002` → your server, and the page travels back the same way. The campus firewall never saw an inbound connection, because there wasn't one: your laptop dialed *out* to the VM, and the tunnel rides inside that call.

#### Troubleshooting

- Works with `curl` on the VM but not from your phone: (a) did you `exit` and re-open the tunnel *after* the restart? `ss -tln | grep 6006` must show `0.0.0.0:6006`, not `127.0.0.1:6006`; (b) is the security group rule saved, TCP, port 6006, source 0.0.0.0/0, on the right instance?; (c) is your phone really using `http://` and really off the Wi-Fi?
- `curl: (52) Empty reply from server` on the VM: the tunnel exists, but your laptop's `ssh` could not connect to the destination you gave it. Check that your server is still running in terminal 1, that the tunnel command says `127.0.0.1:5002` (not `localhost:5002`; see Part 2), and that the port matches.
- `Warning: remote port forwarding failed for listen port 6006` when opening the tunnel: an earlier tunnel session is still holding the port. Find that terminal and `exit` it, or wait a minute, then try again.
- `sudo sshd -T` still says `gatewayports no`: check the drop-in file name ends in `.conf` and that `cat /etc/ssh/sshd_config.d/60-gatewayports.conf` shows the line.
- If you prefer to say it on the command line: `ssh -R 0.0.0.0:6006:127.0.0.1:5002networks-vm` asks for the public bind explicitly. The server still has to allow it (`GatewayPorts yes`, or `clientspecified`, which is what a careful admin would set so that each tunnel has to ask).

---

### Part 5: Clean up

*Doing a bonus? Jump to Part 6 first: it needs your tunnel public and your lab on. Come back here when you are done.*

1. Terminal 1: `Ctrl+C` stops your web server. Terminal 2: `exit` closes the tunnel. Try your phone again: the page is gone, because the front door now leads nowhere.
2. Back in the security group, **Edit inbound rules**, delete the 6006 rule and save. Your VM is back to port 22 only. (Optional: `sudo rm /etc/ssh/sshd_config.d/60-gatewayports.conf && sudo systemctl restart ssh` puts `GatewayPorts` back to its safe default.)
3. EC2 → Instances: **Instance state → Stop instance** (not Terminate!), then on Tab 1, **End Lab**.

---

### Part 6: Bonus (optional, pick one or both)

Both bonuses need your tunnel public (Part 4 working) and some classmates with theirs. Post your `http://203.0.113.25:6006` in the class chat so people can find you. If a classmate's page won't load, the usual reasons are: their tunnel session closed, their lab hit the 4-hour timer, or their IP changed since they posted it.

#### Bonus A: The class gallery (5 minutes)

1. Visit three classmates' URLs, from your phone or your laptop. Everyone's laptop, served through everyone's VM.
2. Watch terminal 1 while classmates visit you: each one shows up as a `GET /` line. They all say `127.0.0.1`, for the same reason Flask did last time: the last hop is your own `ssh` talking to your own server.
3. **Live edit.** Change `index.html` (add a line, a color, anything), save it, and tell a classmate to refresh. No restart needed: the server reads the file on every request. You are live-editing a page that the room is looking at, and the page has never left your laptop.

**Screenshot:** terminal 1 with a run of classmates' requests in it.

#### Bonus B: The guestbook (15 minutes)

A static page proves people can *read* from your laptop. This one lets them *write* to it: every classmate who signs your guestbook appends a line to a file on your disk, through a firewall that allows nothing in.

1. Download `guestbook.py` (attached to this assignment) into your `mysite` folder. It uses only Python's standard library, so there is nothing to install.
2. In terminal 1, press `Ctrl+C` to stop `http.server`, then start the guestbook in its place, with your own name as the argument:
   - Mac/Linux: `python3 guestbook.py YourName`
   - Windows: `python guestbook.py YourName`It listens on the same `127.0.0.1:5002`, so your tunnel keeps working without any change. Check <http://localhost:5002> on your laptop and sign it once yourself.
3. Ask classmates to sign your guestbook from their phones at your `http://203.0.113.25:6006`, and sign theirs. Each signature shows up in terminal 1 as a `>>> NEW ENTRY` line and lands in `guestbook.txt` next to the script. Open that file in VS Code: other people's words, on your disk, delivered through a network that never allowed a connection in.

**Screenshot:** terminal 1 with a few `NEW ENTRY` lines, and the guestbook page in a browser.

Take a minute to read the script; it is about forty lines and every one of them is something from this course. `do_GET` reads `guestbook.txt` and sends it back as HTML. `do_POST` reads the form the browser sent, appends a line to the file, and answers `303 See Other` with `Location: /`, which is HTTP for "now go look at the page again". And the `html.escape` calls are there because someone in your class is going to type `<script>alert(1)</script>` into your guestbook. Without escaping, that would run in the browser of everyone who visits afterwards. (Let them try.)

```
"""A tiny guestbook web server. No installs needed: it only uses Python's standard library.

Run it on your laptop:   python3 guestbook.py YourName     (Windows: python guestbook.py YourName)
It listens on http://127.0.0.1:5002 (your laptop only). Expose it with your reverse tunnel.
Every entry is printed in this terminal and appended to guestbook.txt in the current folder.
"""
import html, sys, time
from http.server import BaseHTTPRequestHandler, HTTPServer
from urllib.parse import parse_qs

OWNER = sys.argv[1] if len(sys.argv) > 1 else "Someone"
BOOK = "guestbook.txt"

PAGE = """<!doctype html><title>{owner}'s guestbook</title>
<body style="font-family:sans-serif;max-width:600px;margin:2em auto">
<h1>{owner}'s guestbook</h1>
<p>This page is served by a laptop that allows no incoming connections at all.</p>
<form method="post">
  <input name="name" placeholder="your name" required>
  <input name="msg" placeholder="say something" required size="40">
  <button>Sign</button>
</form>
<ol reversed>{entries}</ol></body>"""

class Guestbook(BaseHTTPRequestHandler):
    def do_GET(self):
        try:
            lines = open(BOOK, encoding="utf-8").read().splitlines()
        except FileNotFoundError:
            lines = []
        entries = "".join(f"<li>{html.escape(line)}</li>" for line in reversed(lines))
        self.reply(200, PAGE.format(owner=html.escape(OWNER), entries=entries))

    def do_POST(self):
        length = int(self.headers.get("Content-Length", 0))
        form = parse_qs(self.rfile.read(length).decode("utf-8", "replace"))
        name = form.get("name", ["?"])[0].strip()[:40]
        msg = form.get("msg", [""])[0].strip()[:200]
        line = f"{time.strftime('%H:%M:%S')}  {name}: {msg}"
        with open(BOOK, "a", encoding="utf-8") as f:
            f.write(line + "\n")
        print(">>> NEW ENTRY:", line, flush=True)
        self.send_response(303)          # "see other": tell the browser to GET / again
        self.send_header("Location", "/")
        self.end_headers()

    def reply(self, status, body):
        data = body.encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

if __name__ == "__main__":
    print(f"{OWNER}'s guestbook on http://127.0.0.1:5002  (Ctrl+C to stop)")
    HTTPServer(("127.0.0.1", 5002), Guestbook).serve_forever()
```

**Bonus question.** What you built this week is, mechanically, what ngrok, Cloudflare Tunnel and VS Code's port forwarding do for developers. It is also, mechanically, how malware "phones home" and how data walks out of a network that "allows no inbound connections". Put yourself in the campus network admin's chair and look at your laptop's traffic from this lab: what did it look like from the outside? Write one firewall rule that would have stopped it, and say what else that rule would break.

---

You've securely exposed a private web app using an SSH tunnel, configured a cloud firewall rule, and used cloud infrastructure to route traffic through to your laptop. This is the foundation for modern remote access tools, dev tunnels, and secure relays used in everything from internal dashboards to live demos. Welcome to the future of port magic.
