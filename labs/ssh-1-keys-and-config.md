---
title: "SSH 1: Keys and Config"
parent: "Labs and assignments"
nav_order: 13
---

# Lab: SSH 1, Keys and Config

So far you have logged in to your AWS VM with a key that AWS Academy made for you. In this lab, you will create your *own* identity (an SSH key pair), install it on the VM, point your `networks-vm` alias at it, and then look at how the server is protected against attacks, and at who is already trying to get in.

**Submission:** Upload one file (PDF or Word) to Brightspace with:

1. The screenshot from Part 4, step 5: `ssh networks-vm` dropping straight into the `ubuntu@ip-...` prompt, followed by the `Accepted publickey ... ED25519` log line that proves the server accepted *your* key.
2. Your answers to questions Q1 - Q3.

**Before you start**

- **Windows Users:** Use **PowerShell** (not Command Prompt) for all steps.
- **Mac/Linux Users:** Use your standard **Terminal**.
- **Windows users, one rule to remember:** the `~` shortcut for your home folder does *not* work in PowerShell commands. Wherever a Mac/Linux command says `~/.ssh/...`, the PowerShell version is `$HOME\.ssh\...`. We show both everywhere it matters, but if you ever hit "No such file or directory", this is the first thing to check. (Commands you run *on the VM* after `ssh` are Linux commands, so `~` is fine there.)
- You need the `networks-vm` alias from the **SSH Workflow** activity, and `labsuser.pem` in your `.ssh` folder from the **AWS Cloud VM** lab. If you skipped either, Part 1 shows the full config so you can catch up.
- **How to read the commands below:** 203.0.113.25 = your VM's *current* Public IPv4 address (only an example, use yours). networks-vm = the alias you gave your VM. If you picked a different name, use that everywhere.

## Part 1: Today's IP and the "Lab Key" Login

Every time you Start Lab, your VM comes back with a *new* public IP address, so the first job of every session is the same:

1. Go to AWS Academy at [awsacademy.instructure.com](https://awsacademy.instructure.com) (its own Canvas site, separate from our Brightspace course) and log in. Open our Learner Lab course (**AWS Academy Learner Lab [187061]**), go to **Modules** and click **Launch AWS Academy Learner Lab**. This is **Tab 1**, the Learner Lab page.
2. Click **Start Lab** and wait for the circle next to **AWS** to turn green. (And as always: **never click Reset**, it wipes your whole AWS account, VM included.)
3. Click **AWS** to open the AWS Console in a new tab. This is **Tab 2** (allow pop-ups if nothing happens). Check that the region in the top-right corner says **N. Virginia**, then go to **EC2 → Instances**, select `networks-vm` and copy its **Public IPv4 address**.
4. Open your SSH config file and update the `HostName` line with today's address:
   - **Mac/Linux:** `nano ~/.ssh/config`
   - **Windows:** in VS Code, `Ctrl+Shift+P` → **Remote-SSH: Open SSH Configuration File...** → the one in your user folder (ends in `.ssh\config`). *(Avoid Notepad: it likes to save as `config.txt`, which won't work.)*

   Right now your entry should look like this (if you don't have one, create it):

   ```
   Host networks-vm
       HostName 203.0.113.25
       User ubuntu
       IdentityFile ~/.ssh/labsuser.pem
       HostKeyAlias networks-vm
   ```
5. Save, then log in: `ssh networks-vm`. You should land at the `ubuntu@ip-172-31-...:~$` prompt. Type `exit` to come back.

That login worked because of the `IdentityFile` line: `ssh` proved to the server that you hold the private key `labsuser.pem`, and the matching public key is already in `/home/ubuntu/.ssh/authorized_keys` on the VM (AWS put it there when you launched the instance with the `vockey` key pair).

So you are already using key authentication, which is great. But think about where that key came from: **you didn't make it**. AWS Academy generated it, you downloaded it from a web page, and it is the same `vockey` pair for every VM you will ever launch in this lab. It is an identity for *the lab account*, not for *you*. Anyone who gets hold of the `.pem` file *is* you, as far as every one of those VMs is concerned, and if you switch laptops you would just download it again.

Now imagine you manage 50 servers for a company, plus your GitHub account, plus the department's HPC cluster. You do not want a pile of downloaded key files from each of them. The way real systems work is the other way around: **you generate one key pair, on your own machine, and the private key never leaves it.** Only the public half goes out to every server (and service) you need. Let's set that up.

## Part 2: Generate Your Identity

We will generate a modern **Ed25519** key pair on your **own computer** (not on the VM!).

1. Run this command:

   ```
   ssh-keygen -t ed25519 -C "your.name@utrgv.edu"
   ```

   - `ssh-keygen`: The program that creates the lock and key pair.
   - `-t ed25519`: The type of math to use.
     - We use **Ed25519** (Elliptic Curve) instead of the older RSA because it is faster, more secure, and generates much smaller keys.
   - `-C "..."`: The **Comment** (Label).
     - This does not affect the math. It effectively writes a "Nametag" at the end of your Public Key file so you can identify it later (e.g., to know which key belongs to which student, or which of your own devices).
2. **Important:** When asked where to save, just press **Enter** (default location).

   If it asks `Overwrite (y/n)?`, you **already have** a key there (maybe from GitHub). Answer **n** and just use your existing `id_ed25519` for the rest of the lab: one identity per device is exactly the idea.
3. **Passphrase:** Press **Enter** (empty) for this lab. (In real life you would set one; see Part 6.)

   ```
   $ ssh-keygen -t ed25519 -C "your.name@utrgv.edu"
   Generating public/private ed25519 key pair.
   Enter file in which to save the key (/home/you/.ssh/id_ed25519):

   Enter passphrase (empty for no passphrase):

   Enter same passphrase again:

   Your identification has been saved in /home/you/.ssh/id_ed25519
   Your public key has been saved in /home/you/.ssh/id_ed25519.pub
   The key fingerprint is:
   SHA256:UFOBxBSS9MiBFerkCSCk+2oAy2mpYszUtYjc/A9oeGw your.name@utrgv.edu
   The key's randomart image is:
   +--[ED25519 256]--+
   |+.   +***+o.     |
   |o.  .o.*T.       |
   |. . o + .        |
   |.. =oo .         |
   |=.B.*E. S        |
   |oX ==.           |
   |B . ..           |
   |o*   ..          |
   |=     ..         |
   +----[SHA256]-----+
   ```

4. Verify that the keys were actually created.

**Mac / Linux:**

```
ls ~/.ssh/
```

**Windows (PowerShell):**

```
ls $HOME\.ssh\
```

Next to `config` and `labsuser.pem` you should now see two new files:

- `id_ed25519` (Your **Private Key** - Keep Secret! Never upload, email or paste it anywhere.)
- `id_ed25519.pub` (Your **Public Key** - The Lock. Safe to hand out.)

## Part 3: The Handshake (Copying the Key)

We need to add your "Lock" (Public Key) to the server's `authorized_keys` file, right below the lab key. To get in and do that, we use the alias, which still logs in with `labsuser.pem`. Choose the method for your OS.

**Option A: Mac / Linux / WSL**

You have a specialized tool for this:

```
ssh-copy-id -f -i ~/.ssh/id_ed25519.pub networks-vm
```

It should report `Number of key(s) added: 1`.

**Why `-f`?** Normally `ssh-copy-id` first tries to log in with the new key, and skips it if the login succeeds ("already installed"). But our alias *always* succeeds, thanks to the lab key, so without `-f` it would wrongly conclude your key is already there and add nothing. `-f` (force) skips that check.

**Option B: Windows (PowerShell)**

Windows lacks the copy tool, so we do it manually:

1. On your PC, show your public key:
   `cat $HOME\.ssh\id_ed25519.pub`
2. **Highlight and Copy** the whole output (one long line starting with `ssh-ed25519` and ending with your email).
3. SSH into your server: `ssh networks-vm`
4. Run this command *on the server*, pasting your key between the quotes:
   `echo "PASTE_KEY_HERE" >> ~/.ssh/authorized_keys`

(This method works on Mac/Linux too, if `ssh-copy-id` gives you trouble.)

**Check it.** On the server (`ssh networks-vm` if you are not still there), run `cat ~/.ssh/authorized_keys`. You should see exactly two lines: the lab key (`ssh-rsa ...`) and, below it, your `ssh-ed25519 ...` key ending in your email. Each key must be on a single line. Then `exit`.

**Q1.** Your public key just travelled over the internet and now sits in a file on a server in Virginia. Explain why that is perfectly safe, and what would go wrong if you had copied `id_ed25519` (without `.pub`) instead.

## Part 4: Point the Alias at Your Key (and Prove It)

Two keys now open the door. Let's make your alias use *yours*.

1. Open `~/.ssh/config` again (same way as in Part 1) and change the `IdentityFile` line, so the entry reads:

   ```
   Host networks-vm
       HostName 203.0.113.25
       User ubuntu
       IdentityFile ~/.ssh/id_ed25519
       HostKeyAlias networks-vm
   ```
2. **Save and Exit.** (Windows users: yes, `~/.ssh/id_ed25519` with forward slashes is correct *inside the config file*. There, `ssh` expands the `~` itself. It is only in PowerShell commands that you must write `$HOME\.ssh\` instead.)

   **Mac Users:** If you get a "Bad permissions" error about the config file, fix it with: `chmod 600 ~/.ssh/config`
3. **Test.** On your computer, print your key's fingerprint, then connect:

   **Mac / Linux:**

   ```
   ssh-keygen -lf ~/.ssh/id_ed25519.pub
   ssh networks-vm
   ```

   **Windows (PowerShell):**

   ```
   ssh-keygen -lf $HOME\.ssh\id_ed25519.pub
   ssh networks-vm
   ```

   You should drop straight in. But hold on: you dropped straight in *before* this lab too. How do you know it used your new key this time?
4. **Prove it.** The server keeps a log of every login, including *which* key was used. Still on the VM, run:

   ```
   sudo journalctl -u ssh | grep "Accepted publickey" | tail -n 3
   ```

   You will see something like:

   ```
   ... sshd[1843]: Accepted publickey for ubuntu from 198.51.100.7 port 51412 ssh2: RSA SHA256:74ObtWc+LE+r2m100L949DKCE3gwuqLu+eWi4bkqB08
   ... sshd[1902]: Accepted publickey for ubuntu from 198.51.100.7 port 51488 ssh2: RSA SHA256:74ObtWc+LE+r2m100L949DKCE3gwuqLu+eWi4bkqB08
   ... sshd[1967]: Accepted publickey for ubuntu from 198.51.100.7 port 51530 ssh2: ED25519 SHA256:UFOBxBSS9MiBFerkCSCk+2oAy2mpYszUtYjc/A9oeGw
   ```

   The older lines are your Part 1 and Part 3 logins with the lab key (a different key type and fingerprint). The newest line says **ED25519**, and its `SHA256:...` fingerprint matches the one `ssh-keygen -lf` printed on your computer. That is your key.
5. **Take your submission screenshot now:** it should show `ssh-keygen -lf` and its fingerprint, `ssh networks-vm` landing at the `ubuntu@ip-...` prompt with nothing asked in between, and the `journalctl` output with the matching `ED25519` line.

**Permission denied (publickey)?** Your safety net is the lab key. Change `IdentityFile` back to `~/.ssh/labsuser.pem`, log in, and check `~/.ssh/authorized_keys`: your key must be the complete line from `id_ed25519.pub`, on one line, with nothing missing at either end. Fix it (`nano ~/.ssh/authorized_keys`), then switch `IdentityFile` to `id_ed25519` again.

VS Code, `scp` and `rsync` all read the same config file, so they now use your key too. Nothing else to change.

## Part 5: Server Hardening (Verify, Then Watch the Door)

On a freshly installed Linux server, the classic next step is to *disable password logins* so that nobody can brute-force their way in. AWS did that for you before you ever connected. Let's verify it, find out where it is set, and then see why it matters.

1. SSH into the server: `ssh networks-vm`
2. Ask the SSH server for its *effective* settings (what it is actually using, after reading all of its config files):

   ```
   sudo sshd -T | grep -iE "^(passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication|permitrootlogin)"
   ```

   Expected:

   ```
   permitrootlogin without-password
   pubkeyauthentication yes
   passwordauthentication no
   kbdinteractiveauthentication no
   ```

   - `passwordauthentication no`: no password will ever be accepted, no matter how good a guess is.
   - `kbdinteractiveauthentication no`: the "type your password / one-time code" dialog is off as well. (Older guides call this setting `ChallengeResponseAuthentication`.)
   - `permitrootlogin without-password` (shown as `prohibit-password` on some versions): `root` can only log in with a key, never a password. On AWS it can't log in at all; everyone goes through `ubuntu` and `sudo`.
3. Now find *where* that is configured:

   ```
   grep -n "^Include" /etc/ssh/sshd_config
   grep -rn "PasswordAuthentication" /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
   ```

   In the main file, `/etc/ssh/sshd_config`, the line is commented out (`#PasswordAuthentication yes`), which means "use the default", and the default is **yes**! The `no` comes from a small drop-in file, `/etc/ssh/sshd_config.d/50-cloud-init.conf`, written when the VM was first booted. The `Include` line near the top of the main file pulls in that folder, and because `sshd` keeps the *first* value it reads for each setting, the drop-in wins. This is also how you should change SSH settings yourself: add a file in `sshd_config.d/` rather than editing the main file.
4. **Who is knocking?** Your VM's port 22 is open to the whole internet ("Allow SSH traffic from Anywhere" when you launched it). Let's see who noticed:

   ```
   sudo journalctl -u ssh | grep -c "Invalid user"
   sudo journalctl -u ssh | grep "Invalid user" | tail -n 10
   ```

   The first command counts login attempts with usernames that don't even exist on your VM; the second shows the last ten. To see which addresses are the busiest:

   ```
   sudo journalctl -u ssh | grep "Invalid user" | awk '{print $(NF-2)}' | sort | uniq -c | sort -rn | head
   ```

   Your VM has only been online for the few hours you have had the lab running, so the count may still be small. If it is 0, come back to this step at the end of the lab (or next session) and answer with what you see then.

**Q2.** How many "Invalid user" attempts does your VM have, from how many different addresses, and which usernames show up most often? Nobody gave these people your IP address. How did they find your VM, and what do you think is behind the attempts: a person, or something else?

**Q3.** One of those attempts tries to log in as `admin` with the password `admin123`. Using what you saw in step 2, explain what the server does with it. Now imagine the server had `passwordauthentication yes` and a user `admin` with a weak password: what changes, and why does switching to keys fix the problem rather than just making it harder?

## Part 6: Going Further (Optional)

You now have the setup that professionals use day to day. Three things worth knowing:

- **Use the same key everywhere.** Your public key is not AWS-specific. Paste the contents of `id_ed25519.pub` into GitHub (Settings → SSH and GPG keys) and you can `git push` without typing a password. Any Linux server you get an account on (including the university's HPC cluster) works the same way: your public key goes in `~/.ssh/authorized_keys` there.
- **Put a passphrase on it.** Right now, anyone who copies `id_ed25519` off your laptop is you. A passphrase encrypts the private key on disk: `ssh-keygen -p -f ~/.ssh/id_ed25519` (Windows: `ssh-keygen -p -f $HOME\.ssh\id_ed25519`). So you don't have to type it on every connection, `ssh-agent` keeps the unlocked key in memory for your login session: on Mac `ssh-add --apple-use-keychain ~/.ssh/id_ed25519`, on Linux `ssh-add ~/.ssh/id_ed25519`. On Windows the agent is a service that is off by default: once, in an Administrator PowerShell, run `Set-Service ssh-agent -StartupType Automatic` and `Start-Service ssh-agent`; after that, `ssh-add $HOME\.ssh\id_ed25519`.
- **Every time you Start Lab:** new IP, so update the `HostName` line in `~/.ssh/config` first. Everything else (your key, `HostKeyAlias`, VS Code, `scp`) keeps working unchanged. And as always, stop your instance and click **End Lab** when you are done.
