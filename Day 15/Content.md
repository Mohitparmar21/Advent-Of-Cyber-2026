<img width="1907" height="466" alt="15" src="https://github.com/user-attachments/assets/745f798e-fbe1-4224-baea-917e07267c9a" />


**Day : 15 Who Turned Out the Lights?**
**Learn network traffic analysis with Wireshark by investigating a blackout in Wareville.**

**Task : 1 Introduction**

The Story

The lights are out across Wareville. From her window, McSkidy can see the whole town gone dark, every house, the Gazette, the harbour, all of it. Only one building still glows: her own SOC hall, humming along on a generator with a fuel gauge she does not want to look at too closely.

The GET Bandits cut the power. They think the dark hides them. It does not.

Just before the town went black, McSkidy's SOC did one last useful thing. It recorded. Every message that crossed the network in those final minutes got saved to a file, a packet capture, sitting on the desktop in front of her right now.

"If I can read what they sent," she says, pulling the file up on the one monitor still lit, "I can find out where they're hiding."

Taped to the side of that monitor is a coffee-stained sticky note, something she scribbled to herself during training and never got round to throwing away. http, "follow the stream", two lines that mean nothing to her yet. She almost peels it off and bins it in the recycling. Almost.

Little does she know, that grubby sticky note is exactly what she is about to need.

Our job in this room is to sit next to McSkidy and do what she is about to do: open that capture, work out how the GET Bandits switched off the town, and follow the trail back to wherever they are operating from. Everything here happens in a graphical tool called Wireshark. There is no command line, no scripting, just clicking, filtering, and reading.

**Learning Objectives**
By the end of this room, we will be able to:

Explain what a packet is and what a packet capture actually contains
Open a capture in Wireshark and read the packet list
Use a display filter to cut a busy capture down to only the traffic that matters
Follow a single conversation to read exactly what was sent, including login credentials the moment Wireshark decodes them for us
Spot an attacker's signature repeated across many packets

**Prerequisites**

This room assumes no prior networking knowledge and no command line experience. If we have completed the earlier Week 3 room on how defenders watch a network, that is helpful background but not required, everything we need is explained here from scratch.


**Task : 2 What is Network Traffic**

Before we open any tool, it helps to understand what we are actually looking at. Network traffic is just computers sending each other messages, and once we can picture that clearly, everything Wireshark shows us makes sense.

**Packets, the Envelopes of the Internet**

Every time one computer sends data to another, that data gets broken up and wrapped into small chunks called packets. Think of a packet as an envelope. It has a "from" address, a "to" address, and a small amount of content inside. A single web page might be far too big to fit in one envelope, so it gets split across dozens or hundreds of packets, each one sent separately and reassembled at the other end.

This matters for our investigation because it means an attacker cannot send a command without it showing up as one or more packets. If the GET Bandits told the Power Grid to switch off, that instruction physically had to travel across the network as a packet, and that packet is sitting in McSkidy's capture right now.

**IP Addresses, the "From" and "To"**

Every device on a network has an IP address, a set of numbers that acts like a postal address. An IP address looks something like 10.87.45.2. When a packet travels from one computer to another, it carries a source IP address (who sent it) and a destination IP address (who it was sent to).

If we know the IP address of the Power Grid's control system, and we know the GET Bandits' packets are all going to that address, we already have half our case built before we have read a single word of what they actually sent.

Protocols, the Language Being Spoken
Computers do not just send raw data at each other; they agree on a shared language first, called a protocol. Below are a few common network protocols, including HTTP and TCP, which we will encounter directly in this room:

**Protocol	What it is used for**

HTTP	= Loading web pages and talking to web-based control panels
DNS	 = Turning a name like vaulthaxors.thm into an IP address, the network's phone book
TCP  =  The underlying connection that carries HTTP (and much else) reliably from one end to the other

Every packet in a capture is tagged with the protocol it is using, and Wireshark shows us that tag directly. Once we know a packet is HTTP, we know it is almost certainly a web request or a web response, which is exactly what we expect the GET Bandits to be using against a web-based control panel.

<img width="600" height="384" alt="image D15" src="https://github.com/user-attachments/assets/4b0d611b-2855-4775-9cec-667b4dc07b3e" />

**Packet Captures, the Recording**

A packet capture, often called a PCAP, is a file that stores every packet that crossed a network during a given window of time, in the exact order it arrived. It is the closest thing a defender has to CCTV footage for a network. Nothing is summarised or interpreted. It is a raw recording. The truth is in there somewhere, we just have to know how to read it.

This is exactly what McSkidy's SOC produced. In the moments before the blackout, it was quietly writing every packet crossing the Wareville network to a file. We do not need to guess what the GET Bandits did, we can go and read it directly.

**Answer the questions below**

1. What do we call a single "envelope" of data sent across a network?

Ans : packet

2. What piece of information acts like the "from" and "to" address on that envelope?

Ans : IP address

3. What is the name for a saved recording of network traffic? (Four-letter term)

Ans : PCAP


**Task : 3 Getting Starting With Wireshark**

**Introduction to Wireshark**

Wireshark is a free tool that opens a packet capture and lays out every single packet in a list we can actually read. It looks intimidating the first time we open it - rows of numbers and unfamiliar words, but we only need a handful of ideas to get comfortable, and we will practise all of them on a small, harmless file before we go anywhere near the blackout.

**Opening the Training Capture**

Once the desktop loads, double-click training.pcapng inside the artefacts folder. Wireshark opens and immediately shows us a busy-looking screen split into three sections.

=> **The packet list (top),** one row per packet. This is where we will spend almost all of our time
=> **The packet details (bottom-left),** everything Wireshark knows about whichever packet we have selected above
=> **The packet bytes (bottom-right),** the raw data behind that packet, which we can safely ignore for this room

We do not need to understand all three panes to get value out of Wireshark. A working SOC analyst spends most of a shift living in that top pane, scrolling, filtering, and clicking, and only looks at the packet details pane in the bottom-left when a single packet needs a closer look. We will do exactly that in a moment.

Click on any single row in the packet list now, just to see what happens. The packet details pane fills up with a short stack of labelled sections, one for each layer the packet is made of. We do not need to open any of them yet, we just need to know they are there, waiting, whenever we need a closer look at one specific packet instead of the whole list.

**Reading the Packet List**

Look at the column headings across the top of the packet list:

Column	                   What it tells us
No.	                 The packet's position in the capture
Time	               When it was captured, relative to the start
Source	             The IP address that sent the packet
Destination	         The IP address the packet was sent to
Protocol	           What language the packet is speaking, for example HTTP or DNS
Info	               A short, human-readable summary of what the packet is doing

If we wanted to know which computer a piece of traffic was sent to, the Destination column is exactly where we would look. If we wanted to know what kind of traffic we were looking at without reading a single byte of it ourselves, the Protocol column already tells us, Wireshark has done that identification work for us already.

**Filtering Out the Noise**

A real capture can contain thousands of packets, almost all of it irrelevant to whatever we are investigating. Scrolling through all of them by hand would take forever, and most of what we would see has nothing to do with our case. This is where the display filter bar comes in, the text box sitting just above the packet list.

**Click into it and type: http**

Press Enter. The bar turns green to confirm the filter is valid, and the packet list instantly shrinks down to only the HTTP traffic, web requests and responses. Everything else, still sitting safely in the file, is just hidden from view for now. This is the first line on McSkidy's sticky note, and now we know exactly what it does.

Every protocol Wireshark recognises can be used as a filter in this same way, and later on we will build slightly more specific filters using the same bar, but the idea never changes, type something in, press Enter, and the list narrows down to match.

**Reading a Full Conversation**

A single packet only shows us a fragment of a conversation, since a request and its reply usually arrive as separate packets, sometimes several of them each. To read the whole exchange, request and response together, as readable text, we use Follow Stream.

With the http filter still applied, right-click any request in the list and choose Follow > HTTP Stream. A new window opens showing the entire conversation reassembled in plain text, exactly as it was sent, with no need to piece it together ourselves packet by packet.

Try it now on the first HTTP request in training.pcapng. Somewhere in the response, wrapped in a <title> tag, is the name of the page.

The Follow HTTP Stream window showing a reassembled HTTP conversation in plain text, with the page title tag visible in the response

**A Header Worth Knowing**

Every request carries more than just an address to go to. It also carries a short line called the User-Agent, which identifies what program sent it. A normal browser sends something like this:

**User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36**

Attackers do not always bother imitating a real browser, and sometimes they leave a distinctive one behind without meaning to. It is worth glancing at this header on any request that looks out of place, since it can be the easiest way to tell one visitor's traffic apart from everyone else's.

**Reading Login Details in the Packet Details Pane**

Not every login sends its password as a plain form. Some send it inside a request header called Authorization. The town portal has a small staff login page behind one of these, and it is a good place to practise reading one before we meet the real thing.

Filter for requests going to /login:

**http.request.uri == "/login"**

We will see two of them: one is rejected, the next gets through. Click the one that succeeded. In the packet details pane, find the line called Hypertext Transfer Protocol and click the small arrow to open it up. Inside, find a line called Authorization and open that one too.

A line appears underneath it called Credentials. The data actually sent in that header is a jumbled-looking string. This is called base64. Base64 is not encryption; it is just a different way of writing text so it can travel safely inside things like web headers. Turning it back into normal text takes no password and no secret key, just one simple step, and Wireshark has already done that step for us the moment we expanded the Authorization line.

This is the exact technique we will use to read the GET Bandits' own traffic in the next task, only this time there is nothing suspicious in it at all.

**Answer the questions below**

1. Which display filter shows only web (website) traffic?

Ans : http

2. In the packet list, which column tells us which computer a packet was sent to?

Ans : Destination

3. Using Follow HTTP Stream on the training file, what single word appears in the page title?

Ans : welcome

4. The staff login page rejects one request and accepts the next. What credentials does the accepted request use to log in?

Ans : townhall:gingerbread


**Task : 4 Practical: Catching the GET Bandits**

**Investigate the Blackout**

We know what a packet is, we know how to filter, and we know how to follow a stream. Now it is time to point all of that at the capture from the night the lights went out and pull the GET Bandits' traffic out of the noise.

**The Last Thing McSkidy's SOC Recorded**

This is the file McSkidy's SOC saved in the final minutes before the generator took over, the one she has not had time to open properly herself. Somewhere inside it, sitting quietly among ordinary traffic, are the exact messages the GET Bandits sent to switch off the town, and the trail that leads back to wherever they are sending their instructions from.

**Same Tools, New Case**

Nothing about this file is different from the one we just practised on. Same three panes, same filter bar, same Follow Stream. The only thing that has changed is what is actually inside it.

Open blackout.pcapng inside the artefacts folder, and let us find out what the bandits did not think anyone would ever read.

**Answer the questions below**

1. What User-Agent is the attacker using on their requests?

Ans : GET-Bandits/1.0

2. What page did the attacker request to cut the power?

Ans : /admin/blackout

3. What credentials did the attacker use to log into the Wareville Power Grid admin page?

Ans : gridops:black0ut

4. Following the streams, what flag did you find?

Ans : THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}


**Task : 5 Conclusion**

We opened a real packet capture, filtered out the noise, followed a conversation from start to finish, and used one repeated signature to spot an attacker hiding in plain sight. That is the same core workflow a SOC analyst uses on their first day and on their thousandth.

We can now:

= > Explain what a packet, an IP address, and a packet capture are
=> Open a capture in Wireshark and read the packet list
=> Filter a busy capture down to the traffic that matters
=> Follow a stream to read a full conversation in plain text
=> Read a decoded Authorization header without needing to decode anything ourselves
=> Spot a repeated signature shared across an attacker's traffic

Back in Wareville, McSkidy has what she needs. The repeated signature in the GET Bandits' traffic is now unmistakable, and on her one working monitor, the Power Grid's status finally flickers from red toward green. The lights are not back on yet, but for the first time since the blackout began, she has a lead she can act on.
