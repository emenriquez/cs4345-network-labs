---
title: "Lab: Cloud VM on AWS Academy"
parent: "Labs and assignments"
---

# Lab: Cloud VM on AWS Academy

In this activity, we will get to know the AWS Academy Learner Lab and create our first cloud VM (an Amazon EC2 instance). We will keep using this VM for the SSH labs later in the semester, so **do not delete it** when you are done!

**Submission:** Upload one file (PDF or Word) to the **AWS Cloud VM** assignment on Brightspace with:

1. A screenshot of your terminal showing your SSH session to your AWS VM, with the commands and output from Part 4
2. Your answers to questions Q1 - Q5

### Before you start

- Accept the email invitation from AWS Academy and set up your account. AWS Academy has its own Canvas site ([awsacademy.instructure.com](https://awsacademy.instructure.com)), separate from our Brightspace course.
- Use Chrome, Firefox or Edge in a normal window (not incognito/private). If the lab page says "labs.vocareum.com refused to connect", allow third-party cookies or try a different browser.
- You get a $50 budget for the whole course, shown as "Used $X of $50" at the top of the lab page. If you go over, your lab account is disabled and everything in it is lost, so stop your VM every time you are done.
- **Never click "Reset"** on the lab page. It wipes your whole AWS account, including your VM.

### Two tabs: where is everything?

You will be switching between two browser tabs the whole time, so it helps to know which one is which:

- **Tab 1 - the Learner Lab page** (in AWS Academy). This is where you **Start Lab** / **End Lab** and get your SSH key (**AWS Details**). To get back to it: AWS Academy → our course → Modules → Launch AWS Academy Learner Lab.
- **Tab 2 - the AWS Console**. It opens when you click **AWS** on Tab 1. This is where you create and manage your VM (EC2). If you close it, just click **AWS** on Tab 1 again.

![The Learner Lab page (Tab 1) on the left and the AWS Console (Tab 2) on the right. Clicking AWS on Tab 1 opens Tab 2.](images/cloud-vm/fig0_two_tabs.jpg)

### Part 1 - Start the lab and download your key (Tab 1)

1. Log in to AWS Academy and open our Learner Lab course (**AWS Academy Learner Lab [187061]**).
2. Go to **Modules** and click **Launch AWS Academy Learner Lab**. The first time, you will need to accept the terms and conditions.
3. Take a minute to look around the lab page (Figure 1):
   1. **Start Lab / End Lab** - turns your lab environment on and off
   2. The circle next to **AWS** - red = off, yellow = starting, green = ready
   3. The timer - each session lasts 4 hours. Clicking **Start Lab** again during a session resets it to 4:00
   4. The budget ("Used $0 of $50") - it only updates every 8-12 hours, so it always lags behind
   5. **Readme** - the rules of the lab (which services and regions you can use). Worth a skim!
   6. The terminal panel - a Linux shell that runs inside AWS Academy. We won't need it today.

   ![The Learner Lab page with Start Lab (1), AWS Details (2), the AWS link (3) and Reset (!) highlighted.](images/cloud-vm/fig1_learner_lab.jpg)

   *Figure 1: The Learner Lab page (Tab 1). (1) Start Lab, (2) AWS Details, (3) AWS opens the console, (!) never click Reset.*
4. Click **Start Lab** (1) and wait for the circle to turn green. The very first start takes about 5 minutes, after that it is much faster.
5. While you are on this page, get your SSH key: click **AWS Details** (2), then **Download PEM** (Figure 2). This saves `labsuser.pem`, the private key you will use to log in to your VM. Treat this file like a password: don't share it or upload it anywhere. (Download PPK is only for PuTTY. The lab's Readme suggests PuTTY for Windows, but you don't need it: the built-in `ssh` command works on Mac, Linux and Windows 10/11.)

   ![The AWS Details panel with the Download PEM button highlighted.](images/cloud-vm/fig2_aws_details.jpg)

   *Figure 2: AWS Details → Download PEM. Click Close (top right of the panel) when you are done.*
6. Open a terminal on **your own computer** (Mac: Terminal, Windows: PowerShell, Linux: any terminal). Move `labsuser.pem` into your `.ssh` folder (adjust the path if your browser saves downloads somewhere else):
   1. Mac/Linux:

      ```
      mkdir -p ~/.ssh
      mv ~/Downloads/labsuser.pem ~/.ssh/
      ```
   2. Windows (PowerShell):

      ```
      mkdir -Force $HOME\.ssh
      Move-Item $HOME\Downloads\labsuser.pem $HOME\.ssh\
      ```
7. Lock the key so only you can read it (`ssh` refuses to use a key that other users can read):
   1. Mac/Linux: `chmod 400 ~/.ssh/labsuser.pem`
   2. Windows: usually not needed. If `ssh` later complains about an "UNPROTECTED PRIVATE KEY FILE", run these two lines in PowerShell:

      ```
      icacls $HOME\.ssh\labsuser.pem /inheritance:r
      icacls $HOME\.ssh\labsuser.pem /grant:r "$($env:USERNAME):(R)"
      ```
8. Back on the Learner Lab page, click **AWS** (3) to open the AWS Console in a new tab. This is **Tab 2**. (Allow pop-ups if nothing happens.)
9. In the top-right corner of the console, check that the region says **N. Virginia** (5 in Figure 3). The lab only works in us-east-1 and us-west-2, and our SSH key only exists in us-east-1.

   ![The AWS Console home page with the search bar (4) and the region selector (5) highlighted.](images/cloud-vm/fig3_console.jpg)

   *Figure 3: The AWS Console (Tab 2). (4) Search bar, (5) region.*

**Complete:** `labsuser.pem` is in your `.ssh` folder, and the AWS Console is open in the N. Virginia region.

### Part 2 - Launch your VM (Tab 2)

EC2 (Elastic Compute Cloud) is the AWS service for virtual machines. AWS calls each VM an "instance".

1. In the search bar at the top of the console (4), type **EC2** and open it.
2. Click **Launch instance** and fill in the form (Figures 4 and 5):
   1. **Name:** `networks-vm`
   2. **Application and OS Images:** pick **Ubuntu** under Quick Start and keep the default image (currently **Ubuntu Server 26.04 LTS**, 64-bit x86). Notice the **Username** for this image is `ubuntu` (u) - you will need it later.
   3. **Instance type:** keep the default `t3.micro`. Please don't pick anything bigger, it just burns through your budget.
   4. **Key pair (login):** `vockey` (this is the key pair that matches your `labsuser.pem`)
   5. **Network settings:** keep the defaults and make sure **Allow SSH traffic from** is checked and set to **Anywhere (0.0.0.0/0)**. "Anywhere" means any computer on the internet can try to connect to your VM's SSH port, but only someone with your key can log in. You will see a yellow warning about 0.0.0.0/0, that is expected.
   6. **Configure storage:** keep the default (8 GiB)

   ![Launch an instance form: Name set to networks-vm (a), Ubuntu selected (b), username ubuntu (u).](images/cloud-vm/fig4_launch_name_ami.jpg)

   *Figure 4: Launch an instance, top half: (a) name, (b) Ubuntu, (u) the username.*

   ![Launch an instance form: t3.micro (c), key pair vockey (d), Allow SSH traffic from Anywhere (e).](images/cloud-vm/fig5_launch_key_network.jpg)

   *Figure 5: Launch an instance, further down: (c) t3.micro, (d) vockey, (e) Allow SSH traffic from Anywhere.*
3. Click the orange **Launch instance** button on the right, then **View all instances**.
4. Wait until **Instance state** says **Running** (click the refresh button, it takes a minute or two).
5. Check the box next to your VM (1 in Figure 6). In the details below, find the **Public IPv4 address** (2). Write it down, you will need it in Part 3.

   ![The Instances list with networks-vm selected (1), its Public IPv4 address (2) and the Instance state menu (3) highlighted.](images/cloud-vm/fig6_instances.jpg)

   *Figure 6: EC2 → Instances. (1) your VM, (2) its Public IPv4 address, (3) the Instance state menu (Part 5).*

**Complete:** Your VM shows Running, and you have its Public IPv4 address.

### Part 3 - Connect to your VM

**Part 3.1 - From the browser (EC2 Instance Connect)**

1. With your VM selected, click **Connect** (next to Instance state). On the **In web browser** tab, choose **EC2 Instance Connect**, check that the username is `ubuntu`, and click **Connect**.
2. You should get a terminal right in your browser. Run `whoami`, then close that browser tab.
3. If you get an error here, don't worry, just go on to Part 3.2. That is the one we will use all semester.

**Part 3.2 - With SSH from your own computer**

1. In the terminal on your own computer (the one from Part 1), run `ssh` with **your** VM's Public IPv4 address. For example, if the console shows the address **203.0.113.25**, you would type:
   1. Mac/Linux: `ssh -i ~/.ssh/labsuser.pem ubuntu@203.0.113.25`
   2. Windows (PowerShell): `ssh -i $HOME\.ssh\labsuser.pem ubuntu@203.0.113.25`

   Replace the red part with your own address: just the numbers and dots, with no brackets or spaces. 203.0.113.25 is only an example and won't work.
2. The username is always `ubuntu` on Ubuntu VMs in AWS (not your name).
3. The first time, `ssh` asks "Are you sure you want to continue connecting?". Type `yes` to trust the server's fingerprint. We will talk about what that means when we cover SSH.
4. Your prompt changes to something like `ubuntu@ip-172-31-xx-xx:~$` - you're in!
5. Still can't connect from your computer (for example, a network that blocks SSH)? As a backup, the terminal on the Learner Lab page (Tab 1) already has the key, so you can run the same command there: `ssh -i ~/.ssh/labsuser.pem ubuntu@203.0.113.25` (with your address).

**Complete:** SSH from your own computer and get the `ubuntu@ip-...` prompt.

### Part 4 - Look around

Run these commands in your SSH session and take **one screenshot** that shows all of them and their output:

```
whoami
hostname
ss -tn
ss -tln
curl -s https://checkip.amazonaws.com
```

`ss` lists the VM's sockets: `-t` means TCP only, `-n` shows port numbers instead of names, and `-l` shows only sockets that are listening for new connections. `curl` is a command-line HTTP client; `checkip.amazonaws.com` answers with the public IP address your request came from.

**Q1.** In the EC2 console (Tab 2), select your VM, open the **Security** tab and look at the **Inbound rules**. What protocol, port number and source does the rule allow? Which application-layer protocol uses that port, and why does it run over TCP instead of UDP?

**Q2.** Look at the output of `ss -tn` and find your SSH connection (Local = the VM's end, Peer = the other end). What port number is used on the VM's end, and what port number on your computer's end? Why is one of them a well-known number and the other a large, random-looking one?

**Q3.** Look at the output of `ss -tln`. Which port numbers is your VM listening on, and which application-layer protocol uses each one? (Hint: one is 22, look up the other.) The second one only listens on `127.0.0.x` addresses, like `localhost` in our socket programming activity. What does that tell you about who can connect to it?

**Q4.** Imagine you deleted the inbound rule from Q1 and then ran your `ssh` command again (don't actually do it!). Think about TCP's three-way handshake: what happens to the first segment your computer sends, and what would you expect to see in your terminal?

### Part 5 - Shut down (and what changes when you come back)

1. Type `exit` to leave your SSH session.
2. In EC2 → Instances (Tab 2), select your VM, then **Instance state** → **Stop instance** (Figure 7), then **Stop** to confirm. Wait until it says **Stopped** (click the refresh button).
   Do NOT choose **Terminate (delete) instance**. That deletes the VM for good, and we need it for later labs.

   ![The Instance state menu: Stop instance is the right choice, Terminate (delete) instance is the wrong one.](images/cloud-vm/fig7_instance_state.jpg)

   *Figure 7: Instance state menu. Stop instance: yes. Terminate (delete) instance: never.*
3. Now **Instance state** → **Start instance**, wait until it is Running, and look at its Public IPv4 address again (you need it for Q5).
4. Stop the instance again, then go back to the Learner Lab page (Tab 1) and click **End Lab**.

**Q5.** Compare the Public IPv4 address after stopping and starting your VM with the one you wrote down in Part 2. Did it change? What does that mean for your `ssh` command the next time you use the VM?

**Next time you need your VM:** click **Start Lab** on Tab 1 and wait for green. Starting the lab automatically starts your VM too (even if you stopped it), and it gets a *new* public IP. So click **AWS** to open Tab 2, go to EC2 → Instances, copy the new Public IPv4 address of `networks-vm`, and `ssh` in. Your files on the VM are kept between sessions. Since your VM runs whenever your lab is on, stop it and click **End Lab** when you are done.
