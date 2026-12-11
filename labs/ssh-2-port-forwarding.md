---
title: "SSH 2: Port Forwarding"
parent: "Labs and assignments"
nav_order: 14
---

# Lab: SSH 2, Port Forwarding

In this activity you will run a small web app on your AWS VM that nobody on the internet can reach, and then reach it anyway, by tunneling through the one port that is open: SSH.

**Submission:** Upload one file (PDF or Word) to Brightspace with:

1. The screenshot from Part 2.1, step 4: your browser showing `http://localhost:5555/greet/YourName` next to the terminal where Flask logged that request.
2. Your answers to Q1 and Q2.
3. **Bonus (Part 4, optional):** the two screenshots from Part 4 and your answer to Q3.

**How to read the commands below:** networks-vm is the alias for your VM from the SSH labs. Commands marked *(VM)* run inside an SSH session on the VM; commands marked *(laptop)* run in a terminal on your own computer (Windows: PowerShell, Mac/Linux: Terminal).

##### Before you start - get your VM running (the every-session routine)

1. Go to AWS Academy at [awsacademy.instructure.com](https://awsacademy.instructure.com) (its own Canvas site, separate from our Brightspace course) and log in. Open our Learner Lab course (**AWS Academy Learner Lab [187061]**), go to **Modules** and click **Launch AWS Academy Learner Lab**. This is **Tab 1**, the Learner Lab page.
2. Click **Start Lab** and wait for the circle next to **AWS** to turn green. (**Never click Reset**, it wipes your whole AWS account, VM included.)
3. Click **AWS** to open the AWS Console in a new tab (**Tab 2**; allow pop-ups if nothing happens). Check that the region in the top-right corner says **N. Virginia**, then go to **EC2 → Instances**, select `networks-vm` and copy its **Public IPv4 address**. It is new every time you Start Lab.
4. Put today's address on the `HostName` line of your SSH config file (Mac/Linux: `nano ~/.ssh/config`; Windows: in VS Code, `Ctrl+Shift+P` → **Remote-SSH: Open SSH Configuration File...**).
5. Test it *(laptop)*: `ssh networks-vm` should drop you at the `ubuntu@ip-...` prompt.

##### Part 1 - Install Flask and run an example web app on your VM

1. Connect to your VM *(laptop)*: `ssh networks-vm`. Call this **terminal 1**; it stays busy for the rest of the activity.
2. Refresh the package list *(VM)*:

   ```
   sudo apt update
   ```

   This downloads the current catalog of available software; it doesn't change anything yet. (We skip `sudo apt upgrade` today: on a 1 GB VM it takes a while and can stop to ask which services to restart.)
3. Install Flask (a small Python web framework) and git *(VM)*:

   ```
   sudo apt install -y python3-flask git
   ```
4. Following [this example repo](https://github.com/helloflask/flask-examples), grab the examples and start the simplest one *(VM)*:

   ```
   git clone https://github.com/helloflask/flask-examples.git
   cd flask-examples/hello
   flask run
   ```

   You should see:

   ```
    * Debug mode: off
   WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
    * Running on http://127.0.0.1:5000
   Press CTRL+C to quit
   ```
5. You are now running a web app on your VM! Terminal 1 is now "owned" by Flask: it will sit there and print one line for every request it receives. Leave it running. But you probably can't see the app yet...

*[Screenshot to be added: Terminal on the VM showing flask run reporting Running on http://127.0.0.1:5000]*

Flask says it is running on `http://127.0.0.1:5000`, so on your laptop, open <http://localhost:5000> in a browser. This gives us...

*[Screenshot to be added: Browser showing Unable to connect for localhost:5000]*

Now try `http://your VM's public IP:5000` instead. The browser spins for a while and gives up. Two separate walls are in the way, and it is worth seeing both:

- **Flask only listens on the VM's loopback address.** `127.0.0.1` means "this machine, talking to itself". Only programs running *on the VM* can connect to port 5000, just like the `127.0.0.x` listener you found with `ss -tln` in the Cloud VM lab. Your laptop's `localhost:5000` is your *laptop* talking to itself, and nothing is listening there.
- **Your security group only allows port 22.** Even if Flask listened on every address, AWS drops anything arriving at your VM on port 5000 before it gets near the operating system.

Prove the app works from the VM's own point of view. Open a **second terminal** on your laptop (**terminal 2**), connect again, and ask for the page from inside the VM *(VM)*:

```
ssh networks-vm
curl localhost:5000
exit
```

You get `<h1>Hello, World!</h1>` back, and terminal 1 logs the request. So the app is fine; it is just unreachable from outside. That is exactly the problem a tunnel solves.

**Complete:** Flask running in terminal 1, the sad face in your browser, and the Hello, World! HTML from `curl` in terminal 2.

##### Part 2 - Local port forwarding

Next, we will set up a connection using **local port forwarding**. It lets us send a request to a port on our own machine and have it delivered, through the SSH connection, to some port on the far side. We will cover the concepts in class, but here is the shape of the command:

```
ssh -L 5555:<internalIP>:<internalPort> remoteUsername@remoteIP
```

So we are still using `ssh`, however ***-L*** is a flag that specifies we want local port forwarding, and after it:

- `5555` (arbitrary port number) - the port on **our local machine** that we want to use for forwarding. Once this is set up, anything sent to port 5555 on our machine goes through the tunnel.
- `<internalIP>` - the address of the thing you want to reach, **as seen from the remote machine**. It is the remote machine that connects to it, after the request comes out of the tunnel.
- `<internalPort>` - the port of that thing.
- `remoteUsername@remoteIP` - the SSH server that carries the tunnel, exactly as in a normal `ssh` command.

Here is an example with a made-up user and address:

```
ssh -L 5555:localhost:5000 user1@123.123.123.3
```

This says: whenever I connect to port 5555 on my own machine, carry it over SSH to 123.123.123.3 and, from there, connect to `localhost:5000`. The word `localhost` is resolved *by the remote machine*, so it means the remote machine's own loopback address, which is exactly where Flask is listening.

Because our alias already holds the username, the IP and the key, the command for our VM is shorter:

```
ssh -L 5555:localhost:5000 networks-vm
```

Everything in `~/.ssh/config` still applies: `-L` just adds the tunnel on top of the normal login. The command is the same in PowerShell and in Terminal.

###### Part 2.1 - Forward a local port to your VM's Flask port

Your Flask app is listening on port 5000 ***on the VM***. We will connect port 5555 on your laptop to it.

1. In terminal 2 *(laptop)*, open the tunnel:

   ```
   ssh -L 5555:localhost:5000 networks-vm
   ```

   You land at a normal `ubuntu@ip-...` prompt, as if nothing special happened. The tunnel exists for as long as this session is open, so leave terminal 2 alone. (If you want a tunnel with no shell attached, add `-N`: `ssh -N -L 5555:localhost:5000 networks-vm`. It looks like it hangs; that is the tunnel, waiting.)
2. On your laptop, open <http://localhost:5555> in your browser. Now you see the app (no sad face):

   *[Screenshot to be added: Browser showing Hello, World! at localhost:5555]*
3. Now open `http://localhost:5555/greet/YourName` (with your own name at the end). The example app has a route that greets whoever is in the URL.
4. Look at terminal 1. Flask logged both requests, something like:

   ```
   127.0.0.1 - - [03/Nov/2026 15:12:41] "GET / HTTP/1.1" 200 -
   127.0.0.1 - - [03/Nov/2026 15:13:05] "GET /greet/Erik HTTP/1.1" 200 -
   ```

   **Take your submission screenshot now:** the browser showing your greeting, and terminal 1 showing the matching log line.

**Complete:** Your name greeted at localhost:5555 and logged by Flask on the VM.

Trace the path of that page load in your head: browser → port 5555 on your laptop → `ssh` on your laptop → port 22 on the VM → `sshd` on the VM → port 5000 on the VM's loopback → Flask, and the HTML comes back the same way. This is also exactly what VS Code did for you in the SSH Workflow activity when it popped up **Open in Browser** for the web server you started: the **Ports** tab is a point-and-click `ssh -L`.

**Q1.** Flask logged your request as coming from `127.0.0.1`, not from your laptop's IP address. Using the path above, explain who actually opened the connection to port 5000, and why Flask has no way of knowing your laptop was involved.

**Q2.** Your security group still allows only port 22, yet you just loaded a web page that is served on port 5000. Explain why the security group did not stop it. Then think like the campus network admin watching the traffic between your laptop and AWS: what would they see, and what would they *not* be able to see?

##### Part 3 - Clean up

*Doing the bonus? Jump to Part 4 first: it needs Flask still running and your lab still on. Come back here when you are done.*

1. In terminal 1, press `Ctrl+C` to stop Flask, then `exit`.
2. In terminal 2, `exit` (or `Ctrl+C` if you used `-N`). The tunnel closes with the SSH session; `localhost:5555` goes back to being a port where nothing listens.
3. In EC2 → Instances (Tab 2), **Instance state → Stop instance** (not Terminate!), then back on Tab 1, **End Lab**.

##### Part 4 - Bonus: share your app with a classmate (tunnel-only)

Your app is reachable only through SSH, and SSH only lets in the keys listed in `~/.ssh/authorized_keys`. So if you want a classmate to see your app, you give them an entry in that file. But not a normal one: an entry on a **leash**, that can do nothing on your VM except build a tunnel to port 5000. No shell, no commands, no other ports. This is how, in real life, you would give a contractor access to one internal dashboard without handing them your server.

Work in pairs (a group of three works as a ring: A hosts B, B hosts C, C hosts A). Each of you plays both roles, **host** (the VM owner) and **guest**, so do the steps once, then swap. Both labs must be on and both Flask apps running (terminal 1 from Part 1). The two of you will need a way to send each other two pieces of text: a public key and an IP address. Any chat or email is fine, for reasons that will become clear.

**Submission for the bonus:** (1) a screenshot of your browser at `http://localhost:5556/greet/YourName`, greeted by your *classmate's* VM, next to your terminal 1 showing your classmate's request arriving at *your* app; (2) a screenshot of step 6, where your attempt to get a shell on your classmate's VM is turned away. Plus Q3.

1. **Guest: send your public key to the host.** On your laptop, print it (Mac/Linux: `cat ~/.ssh/id_ed25519.pub`, Windows: `cat $HOME\.ssh\id_ed25519.pub`) and paste the whole line to your classmate. This is the public half, the same one you installed on your own VM in the SSH Keys lab, and it is safe to send over anything: chat, email, a sticky note. Your classmate can do nothing with it except *let you in*. The file without `.pub` never leaves your laptop, for anyone, ever.
2. **Host: add the key to your VM, on a leash.** Open a new terminal on your laptop (or `exit` your tunnel in terminal 2 and reuse it), `ssh networks-vm`, and run this as **one line** *(VM)*, pasting your classmate's key where indicated and keeping everything inside the single quotes:

   ```
   echo 'restrict,port-forwarding,permitopen="localhost:5000",command="echo tunnel-only" PASTE_CLASSMATE_KEY_HERE' >> ~/.ssh/authorized_keys
   ```

   Check with `cat ~/.ssh/authorized_keys`: three lines now, and the new one starts with `restrict` and ends with your classmate's email. The options before the key are the leash, and each one matters:
   - `restrict` - turn off everything this key would normally be allowed: port forwarding, agent forwarding, X11, getting a terminal.
   - `port-forwarding` - turn port forwarding back on. Only that.
   - `permitopen="localhost:5000"` - and only to this one destination. The match is literal: a guest who asks for `127.0.0.1:5000` is refused.
   - `command="echo tunnel-only"` - if the guest asks for a shell, or for any command, run *this* instead and hang up. Without it, `restrict` would still let them run commands (it only takes away the terminal), so this is the piece that makes the key really tunnel-only.
3. **Host: tell the guest your VM's current public IP** (EC2 → Instances). It's public anyway: every scanner on the internet has already found it, as your Part 5 log from the SSH Keys lab shows.
4. **Guest: open the tunnel.** In a new terminal on your laptop (keep your own tunnel in terminal 2 open too):

   ```
   ssh -N -L 5556:localhost:5000 ubuntu@CLASSMATE_IP
   ```

   Type `yes` for the host key (it is a VM you have never talked to). It then sits there silently: that is the tunnel. Notes: no `-i` is needed, because `ssh` tries `~/.ssh/id_ed25519` on its own; port **5556** is deliberately different from your own tunnel's 5555; and `-N` is **required** here, because asking for a shell would trigger the host's `command=` and the connection would end.
5. **Guest: visit your classmate's app.** Open `http://localhost:5556/greet/YourName`. Two tabs, 5555 and 5556, two different VMs, both at "localhost". Meanwhile your classmate's terminal 1 logs your request, and once you have swapped roles, yours logs theirs. That is screenshot 1.
6. **Guest: try to misbehave.** In yet another terminal, try to get a shell, then a command, then a tunnel to a port you were not given:

   ```
   ssh ubuntu@CLASSMATE_IP
   ssh ubuntu@CLASSMATE_IP 'cat /etc/passwd'
   ssh -N -L 5557:localhost:22 ubuntu@CLASSMATE_IP
   ```

   The first two print `tunnel-only` and drop you back at your own prompt. For the third, open a second window and run `curl localhost:5557`: the tunnel terminal answers `administratively prohibited`. Screenshot 2 is the first of these: the shell attempt and the prompt you landed back on. Close the third with `Ctrl+C`.
7. **Host, optional: see it from the server's side.** *(VM)* `sudo journalctl -u ssh | grep "Accepted publickey" | tail -n 5`. Your classmate's logins show up with a *different* fingerprint from yours, which is how the server tells you apart, even though both of you are "ubuntu".
8. **Swap roles** and do steps 1-6 the other way around.
9. **Host: revoke.** When you are both done, take the leash off entirely: *(VM)* `nano ~/.ssh/authorized_keys`, move to your classmate's line, press `Ctrl+K` to cut it, then `Ctrl+O`, `Enter`, `Ctrl+X`. Their *next* connection attempt is refused (a tunnel that is already open stays up until it is closed). Access control on a Linux server is, in the end, lines in a text file: who gets in is which keys are listed, and how much they can do is what is written in front of them.

**Complete:** Greeted by your classmate's VM on port 5556, your classmate greeted by yours, and a shell attempt turned away with `tunnel-only`. Then go do Part 3.

**Q3.** Suppose the host had left out `restrict` and `command=...` and written only `permitopen="localhost:5000" ssh-ed25519 ...`. What could the guest now do on the host's VM? And a second question: in the host's Flask log, the guest's requests look exactly like the host's own, both from `127.0.0.1`. Who *can* tell the two of you apart, and using what?
