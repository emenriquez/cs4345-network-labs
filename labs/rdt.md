---
title: "Lab: RDT, Reliability of Data over UDP"
parent: "Labs and assignments"
---

# Lab: RDT, Reliability of Data over UDP

In this activity, we will be considering the limitations of UDP and implementing our own methods to try and improve the reliability of data sent over this type of connection. We will discuss and begin work on this during our class session! You may work with a partner for this exercise. Starter code: [`NetworksChallenge1.zip`](files/NetworksChallenge1.zip) (`UDPClient.py`, `UDPServer.py`, `utils.py`, message files).

**Submission**: You will submit a written response for your proposed protocols in Part 1 and Part 2, and your code implementations. Lastly, submit a screenshot of your test score!

##### Part 1 - Out-of-order Segments

In this exercise, we are sending messages to a server and receiving a response as a simulation of sending messages through the network over UDP to another user, or requesting from a server. Since UDP does not guarantee that segments will arrive in the correct order, our task as computer scientists is to come up with a way to avoid the segments that are sent arriving out of order on the recipient side.

1. Write your protocol out for how you would do this in plain language. Make sure you consider that our protocols involve agreed upon steps for **both the sender and receiver**. Also keep in mind that we have no control over what the server is doing in this code, which is simulating the network delivery over IP, which we also do not control.
2. We have a Python script which will send messages (randomly generated sentences) which will be messed up as they go through our simulated network and back to you as the recipient. You will be working in the **UDPClient.py** script. However make sure your server is running before you run your client, just like we did in class previously!
3. Try to implement your protocol in Python! You can work in the ***prepMsg()*** and ***parseResponse()*** functions I have setup here, but if you have another solution feel free to implement it outside of these functions if needed! In case your Python is not too strong and you are unsure about your implementation, be sure to comment on what your instructions are doing

   - After you implement your solution, you can enable the testing by setting the ***Done*** variable to ***True***. When you run your script you should see a score! Our goal is to push this up as high as possible toward 100%. About 5% of message segments will be corrupted, so even if your solution is optimal you will probably still not see 100% at this stage.

##### Part 2 - Corrupted (or dropped) Segments

For the next task, we will try to deal with simulated corruption of message segments. UDP also does not guarantee that 100% of segments will arrive at the recipient, so our server "network" is simulating this by randomly replacing about 5% of segments (words in the sentences that make up each message) with a corrupted version, which will show up in your received messages as **"!@#$"**.

1. Just like Part 1, you will brainstorm a protocol that your client and server can use to make sure that you are still able to construct the full message in the case that segments are corrupted during transit. This may not align with something you implement in Python given the restrictions of our little toy setup, but try to go into more detail in the planning of this protocol here.
2. If possible, implement or experiment with your protocol in the Python script to push your score up even further toward 100%
