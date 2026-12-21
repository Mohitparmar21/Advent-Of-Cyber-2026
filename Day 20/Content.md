

**Day : 20 Casing the Joint**
**Use nmap to scan the server, follow the clues, and knock your way to the flag.**


**Task : 1 Introduction**


**The Story**

<img width="2880" height="450" alt="image" src="https://github.com/user-attachments/assets/a6914d33-ae73-4164-a22b-c0ad36e735ac" />


It's Week 3 of Advent of Cyber 2026, and Wareville is dark. Techo has seized the town's power grid control server and locked down access, cutting electricity to thousands of homes right before the holidays. McSkidy and Echo are done playing defence. It's time to hit back.


<img width="1800" height="1200" alt="image" src="https://github.com/user-attachments/assets/9706c0d1-e46b-432f-8a57-b2c9dd27066a" />

Before she can do anything, she needs to know what she's up against. The seized server is live on the network, and somewhere on it is a control channel — a hidden port the Bandits are using to maintain access to the grid. Find that channel and you've found the way back in. This room is step one of McSkidy's offensive: casing the joint.

You're running McSkidy's recon. Let's map the grid.

**Prerequisites**

Basic Linux command line (running commands, reading output)
A rough idea of what a port is — you don't need to be an expert; we'll explain everything as we go

**Learning Objectives**

By the end of this room, you'll be able to:

Run a basic TCP port scan with nmap and interpret the results
Use -p- to scan all 65535 TCP ports
Detect service names and version strings with -sV
Grab a raw service banner using netcat (nc)
Run a UDP scan with nmap -sU and understand why it behaves differently
Perform a port knock sequence to open a gated TCP port

**Connecting to the Machine**

Before moving forward, review the questions on the connection card below:

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/450884ea-6357-487f-ad8a-edddb33804d5" />



**Task : 2 A Knock Before Chirsmas**

Port scanning is the art of finding out which doors on a target machine are open and what's listening behind them. Think of it as an apartment building. You can knock on each door and, if you get an answer, it means someone is home, i.e. the port is open.

Nmap (Network Mapper) is the industry-standard tool for this. It sends packets to each port and watches for responses that indicate whether a port is open, closed, or filtered.

When McSkidy cases a target, she works through the ports methodically: default scan first, then dig into what she finds. That's the workflow we'll follow here.

**Step 1: The Default TCP Scan. **

<img width="1800" height="1200" alt="image" src="https://github.com/user-attachments/assets/11d95a1a-bab3-410b-87da-1c2d4d2e5739" />


Start with a basic nmap scan against the power grid server:

**=> nmap 10.48.187.53**

By default, Nmap scans the 1000 most commonly used TCP ports. It's a sensible starting point, because most services live in well-known ranges. The output gives you a table of open ports and Nmap's best guess at the service behind each one.


<img width="1800" height="1200" alt="image" src="https://github.com/user-attachments/assets/031753fa-be78-43f7-907d-ea47d87b077b" />


You should see four open ports:

**AttackBox Terminal** : 

**root@ip-10-80-95-82:~# nmap MACHINE_IP
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-07-16 11:46 UTC
Nmap scan report for MACHINE_IP.eu-west-1.compute.internal (MACHINE_IP)
Host is up (0.00012s latency).
Not shown: 996 closed tcp ports (reset)
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
3000/tcp open  ppp
8080/tcp open  http-proxy**

Four open TCP ports. The third column is Nmap's guess based on well-known port assignments. It's not always accurate, and it tells you nothing about software versions. We'll fix both of those shortly.

**What about the other 64535 ports?**

The default scan doesn't touch them. To cover every possible TCP port, add -p-:

=> **nmap -p- MACHINE_IP**

This takes longer but it's the only way to catch services hiding on unusual ports. For now, the full scan found what we need (notice that port 1225 appears as filtered). It exists, but it's gated behind a firewall rule. That's the control channel. We'll get to it.


**AttackBox Terminal** :

**root@ip-10-80-95-82:~# nmap -p- MACHINE_IP
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-07-16 11:46 UTC
Nmap scan report for MACHINE_IP.eu-west-1.compute.internal (MACHINE_IP)
Host is up (0.00012s latency).
Not shown: 65530 closed tcp ports (reset)
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
1225/tcp filtered slinkysearch
3000/tcp open  ppp
8080/tcp open  http-proxy**

**Step 2: Reading the Power Grid Operations Dashboard (Port 80)**


<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/daf2254b-f855-472b-b42b-cf7f3c10f8bb" />


Open a browser to http://MACHINE_IP, or use curl from the terminal:

=>  **curl http://MACHINE_IP**

This is the Power Grid Operations Dashboard — the grid's own internal status page, now tampered with by the GET Bandits. Reading web interfaces is a habit worth building: services routinely expose information in their UI that helps you understand the broader system.

In this case, the Bandits left something behind. If you are using a browser, right-click the page, then View-Source.

<img width="2150" height="1186" alt="image" src="https://github.com/user-attachments/assets/803abcb9-9cf2-4f22-8ef8-2f5d190fe897" />

<img width="2150" height="812" alt="image" src="https://github.com/user-attachments/assets/c4819758-6f95-4ef7-a1ce-7dbc5ef07a4d" />


The dashboard contains a notice that reads:

"grid relay still broadcasting on UDP 40311, kill it later"

That's the hint we need. There's a UDP service broadcasting on port 40311. We'll come back to scan it once we've finished on TCP.

**Step 3: Service and Version Detection on Port 8080**

<img width="1800" height="1200" alt="image" src="https://github.com/user-attachments/assets/cb4d690c-137b-4f82-90e1-18bd073b4dd3" />


Nmap's default scan tells you a port is open. It doesn't tell you what is actually running there or which version. That's where -sV comes in. It asks Nmap to probe each port more aggressively and return a real service name and version string. Using our apartment building example, when someone replies to your first knock, you can then ask them questions about who's living there.

Run a targeted version scan on port 8080:

=> **nmap -sV -p 8080 MACHINE_IP**

The -p 8080 flag limits the scan to just that port.


Note: This scan may take a few minutes.

**AttackBox Terminal :**

**root@ip-10-80-95-82:~# nmap -sV -p 8080 MACHINE_IP
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-07-16 11:46 UTC
Nmap scan report for MACHINE_IP.eu-west-1.compute.internal (MACHINE_IP)
Host is up (0.00012s latency).
PORT     STATE SERVICE    VERSION
8080/tcp open  http-proxy GridManager/1.6.1**

The output will now show a version string:

**8080/tcp  open  http  GridManager 1.6.1**

This is GridManager, the grid's own management software, still running on an old version. That version number matters. A penetration tester immediately checks known vulnerability databases: is there a CVE for GridManager 1.6.1? Spotting outdated grid software is often exactly how attackers find a weak point, and it's how defenders know what to patch first.

**Step 4: Banner Grabbing Port 3000 with Netcat**


<img width="1800" height="1200" alt="image" src="https://github.com/user-attachments/assets/1454d2ef-d03b-4f1c-b953-b43f4d1103e4" />


Version detection with -sV works by sending standardised probes. Banner grabbing is the raw alternative: you connect directly to a port and read whatever the service sends back the moment you connect. In our apartment building, instead of someone just saying "Yes, who is this?" after you knock, they can say "This is John, who is this?".

Some services are chatty and hand over useful information immediately, including flags.

Use nc (netcat) to connect to port 3000:

**=> nc MACHINE_IP 3000**

**AttackBox Terminal** :

root@ip-10-80-95-82:~# nc MACHINE_IP 3000
+--------------------------------------------------+
|                Techo-Relay v3.1                  |
+--------------------------------------------------+
|  Crew-only comms daemon.  If you are reading     |
|  this, you are either one of us or you are       |
|  very much not supposed to be here.              |
|                                                  |
|  Credentials dumped from comms relay:            |


Techo's daemon will respond with its banner. Read it carefully, as it contains a flag in the greeting message, a piece of Techo's own comms infrastructure leaking data it shouldn't.

Press Ctrl+C to close the connection once you have the flag.

**Step 5: UDP Scanning the Grid Relay Beacon (Port 40311)**


<img width="1800" height="1050" alt="image" src="https://github.com/user-attachments/assets/08d6ab6a-00a4-4dbf-bc2c-cf9554aee908" />


Everything so far has been TCP. UDP (User Datagram Protocol) works differently: it's connectionless, so there's no handshake. When Nmap sends a UDP probe and gets no reply, it can't tell whether the port is open and silent or simply not there. So, UDP scanning is slower and the results are less definitive than TCP.

To send raw UDP probes, you'll need elevated privileges. Scan the specific port the dashboard told us about:

=> **sudo nmap -sUVC -p 40311 MACHINE_IP**

U: puts nmap into UDP mode.
V: starts service versioning.
C: runs default scripts to aid in fingerprinting the service.

**AttackBox Terminal :**

**root@ip-10-80-95-82:~# nmap -sUVC -p 40311 MACHINE_IP
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-07-16 11:57 UTC
Nmap scan report for MACHINE_IP.eu-west-1.compute.internal (MACHINE_IP)
Host is up (0.00034s latency).
PORT      STATE SERVICE VERSION
40311/udp open  unknown
| fingerprint-strings: 
|   DNSStatusRequest, DNSVersionBindReq, NBTStat, ONCRPC_CALL, RPCCheck: 
|     **** GRID RELAY BEACON **** 
|     Wareville Power-Grid Relay Frequency 40311
|     have found the grid relay broadcast!
|     control channel is locked down.**

When the Grid Relay Beacon responds, Nmap will show the port as open and include the service's response in the output. That response contains the port-knock sequence, three port numbers, in a specific order. Write them down. It also tells you what port opens if you knock correctly.

**Step 6: Port Knocking to Open Port 1225**


<img width="1800" height="1200" alt="image" src="https://github.com/user-attachments/assets/694ea8e4-2e2a-4b85-aa4d-79c65e1d1c64" />


Port knocking is a firewall technique where a specific sequence of connection attempts to closed ports triggers a firewall rule that temporarily opens a new port. The firewall daemon watches silently for the pattern. When it sees the right ports hit in the right order, it opens the gated port for your IP address only. Think about it this way: there can be an apartment where the owner won't reply to you, unless you've knocked on three (or more) other doors in correct succession.

The Grid Relay Beacon gave you the sequence: 24, 12, 2026. Knock on those ports, in exactly that order.

=> **nmap -Pn -n -p 24 MACHINE_IP && nmap -Pn -n -p 12 MACHINE_IP && nmap -Pn -n -p 2026 MACHINE_IP**

The && operator runs each command strictly in order — that matters, because the knock daemon expects the ports to arrive in the right sequence. If they arrive out of order, the knock fails and port 1225 stays shut.

The -Pn and -n flags matter more than they look. -Pn skips host discovery and -n skips DNS resolution, so each scan completes almost instantly rather than pausing on a slow lookup. The knock daemon expects the full sequence within a tight window. If your scans are slow, the sequence can time out before the last knock lands and the whole thing fails.

**Step 7: Connecting to Port 1225 — The Way In**

<img width="1800" height="1200" alt="image" src="https://github.com/user-attachments/assets/f22a7487-6f07-4385-b022-710d59e3bd00" />


After a successful knock, port 1225/tcp opens for your IP. Verify it:

=>**nmap -p 1225 MACHINE_IP**

You should see 1225/tcp open. Now connect with netcat:

=> **nc MACHINE_IP 1225**

**AttackBox Terminal :**

root@ip-10-80-95-82:~# nc MACHINE_IP 1225
+--------------------------------------------------+
|    *** TECHO'S RELAY UNLOCKED - ACCESS OK ***    |
|                                                  |
|   You found the way in.                          |
|   Techo did not expect anyone left               |
|   in town to come knocking.                      |
|                                                  |
|   Here is your proof of access:                  |

This is Techo's control channel into the power grid, the hidden port they're using to maintain their grip on the system. You've found the way in. The service will confirm it with the final flag.


**Answer the questions below**

1. How many TCP ports were open on the initial nmap scan?

Ans : 4

2. What version string does the service on port 8080 report?

Ans : 1.6.1

3. What flag does the Techo-relay service on port 3000 reveal in its banner?

Ans : THM{b4nd1t_c0mms_l3ak3d}

4. What is the port-knock sequence broadcast by the Techo-relay on UDP 40311?

Ans : 24,12,2026

5. Which TCP port opens after a successful knock?

Ans : 1225

6. What is the final flag from the uncovered service?

Ans : THM{f0und_th3_w4y_1n}








