---
title: "Packet Tracer: DNS"
parent: "Labs and assignments"
nav_order: 6
---

# Packet Tracer: DNS (HW)

Chapter 2 · due Sep 29 · 100 pts · activity file: [`DNS.pka`](files/DNS.pka)

In this lab you configure and test a small DNS server. Complete the activity in `DNS.pka`, then submit your answers to the questions below.

## DNS lab: concept questions and analysis

1. During Parts 5 and 6, you added secondary records to your DNS server. If you were to shut down the Primary DNS Server (192.168.1.10) but keep the Secret Intranet Server (192.168.1.11) powered on, would you still be able to access the site by typing `secret.utrgv.test`? Explain the logic behind your answer.
2. Extension of question 1: would you be able to access the secret server using its IP address if the DNS server was shut down?
3. Security implications (based on the Rogue Node task): if you were a real attacker, why would you want to control someone's DNS settings? Give one specific example of a "phishing" scenario where this would be more effective than just sending a suspicious link in an email.

## HTML for the web server (Part 3)

Part 3 asks you for some HTML to customize your web server. The code is just to show that we can customize the page; use this:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Packet Tracer Web Server</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f0f2f5;
            color: #333;
            text-align: center;
            padding: 50px;
        }
        .container {
            background-color: white;
            border-radius: 15px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            padding: 30px;
            max-width: 600px;
            margin: auto;
            border-top: 8px solid #007bff;
        }
        h1 { color: #007bff; margin-bottom: 10px; }
        .status-badge {
            background-color: #28a745;
            color: white;
            padding: 5px 15px;
            border-radius: 20px;
            display: inline-block;
            font-size: 0.9em;
            margin-bottom: 20px;
        }
        p { line-height: 1.6; font-size: 1.1em; }
        .logic-check {
            background-color: #fff3cd;
            border-left: 5px solid #ffc107;
            padding: 15px;
            margin-top: 25px;
            text-align: left;
        }
        footer { margin-top: 30px; font-size: 0.8em; color: #777; }
    </style>
</head>
<body>

    <div class="container">
        <h1>Server 1: Online</h1>
        <div class="status-badge">HTTP Response: 200 OK</div>

        <p>Congratulations! If you are seeing this page, your <b>DNS Resolution</b> and <b>IP Routing</b> are working perfectly.</p>

        <div class="logic-check">
            <strong>Network Logic Check:</strong>
            <ul>
                <li>Your browser sent a UDP query to the DNS server.</li>
                <li>The DNS server mapped the URL to this IP address.</li>
                <li>Your browser established a TCP 3-way handshake with me.</li>
                <li>I just sent you this HTML via a <code>GET</code> request.</li>
            </ul>
        </div>

        <p style="margin-top: 20px; font-style: italic;">
            "The network is the computer."
        </p>
    </div>

    <footer>
        CSCI Computer Networks | Packet Tracer Lab 1
    </footer>

</body>
</html>
```
