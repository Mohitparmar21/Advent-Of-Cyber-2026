<img width="1912" height="387" alt="Day 13" src="https://github.com/user-attachments/assets/c3f50b1a-a770-4161-ac80-b7503ae84aae" />

**Day : 13 Neighbourhood Watch**
**Wareville has gone dark, but McSkidy's SOC is still online. Read the records sent by town systems and decide which alert needs further investigation.**

**Task : 1 The Town Goes Dark**

**Day : 13 The Story**

The lights flicker once, twice, then Wareville disappears into darkness.

McSkidy's **Security Operations Centre (SOC)** stays online on its backup generator. On her screens the bank, hospital and school have all stopped reporting,
while the Grid Training Centre shows a single alert.

She cannot walk to every computer in town, and she does not need to, because every device, application and security tool keeps records of what it does. 
The SOC brings those records together in one place, where a single analyst can watch the whole town from one desk, and that idea is our starting point tonight.

Read from left to right, a school laptop is the source that made the connection, and the firewall in the middle checked it against its rules and allowed it.
The school website on the right is the destination the connection reached, and a note below says the action would read blocked if a firewall rule had stopped it.

**Learning Objectives**

By the end of this room, we will be able to:

Explain what a Security Operations Centre (SOC) does
Describe how a Security Information and Event Management (SIEM) system collects logs from across a network and turns them into alerts
Recognise host and network log sources
Describe the difference between an event, a log, an alert and an incident
Identify the source and destination in a simple network record
Weigh an alert against its supporting context
Decide when suspicious activity should be escalated, and write a clear hand-off

This is a beginner room, so neither prior experience nor a virtual machine is needed. Everything runs in the Wareville Watch site in the browser,
and McSkidy will take us through each step.


**Watching a Network**

A **network** connects devices so they can exchange information. Every time one device talks to another, the record has two ends we care about:
the **source** is where the activity started, and the **destination** is where it was going.

Open **Wareville Watch** and select **Begin the patrol** to see the first record it has for us:


**Time:         08:02
Source:       SCHOOL-LAPTOP-03
Destination:  school.wareville.local
Action:       Allowed**

As a plain sentence, this says that at 08:02 the laptop **SCHOOL-LAPTOP-03** connected to the school website, and the connection was allowed.
The **Action** field is the decision made by whatever sat in the connection's path, 
in this case a firewall that checked the connection against its rules and let it through.

A connection that a firewall rule stops would show **Blocked** instead. This record looks like normal activity that the SOC can see, 
and once we know what normal looks like, an odd record later in the night will stand out.

Read the record in Wareville Watch, then answer the two questions below and move on to the SIEM.

**Answer the questions below**

1. Which device started the normal connection?

Ans : SCHOOL-LAPTOP-03

2. Where was the connection going?

Ans : school.wareville.local


**Task : 2 How a SIEM Work**

Let's look at the tool the SOC uses to watch the whole town from one place, and at how the records reach the analyst's desk.

**Logs Are Everywhere**

Every device in Wareville keeps a record of what it does. A laptop notes who signed in, a server notes which files were opened,
and the town's network kit notes which connections were made. Two words to start with:

=> An **event** is a single thing that happened on a device or network, such as a login, a file being opened or a connection being made.
=> A **log** is a stored record of one or more events.

On their own, these logs are scattered across hundreds of devices, and there are far more of them than anyone could read by hand. 
That is the problem a SIEM is built to solve.

**Where Logs Come From**

Logs come from two broad kinds of source, and a good SOC watches both:

**Host sources** are the devices themselves, the laptops, workstations and servers.**SCHOOL-LAPTOP-03** recording a sign-in, or **BANK-SERVER-01** recording a file access, are host logs.
**Network sources** sit between devices and watch the traffic that passes, such as firewalls, proxies and Domain Name System (DNS) servers.**TOWN-DNS-01** recording which addresses were looked up is a network log.

Host logs tell us what happened on a machine, and network logs tell us what travelled between machines. 
Together they give a fuller picture than either could alone.

**Collecting the Logs**

Reading each device one by one would defeat the point of a SOC, so the logs are brought to the analyst instead.
A small **agent** or forwarder on each device sends its logs to one central platform: a **Security Information and Event Management (SIEM)** system.

The Wareville Watch network view shows this exactly. Every device sends its records inward to the SIEM in the middle,
and the SIEM lines them up in one common format and stores them together so they can be compared. This gathering step is called **log collection**, or **ingestion**.

**Turning Logs into Alerts**

Once the logs sit in one place, the SIEM **correlates** them and runs **detection rules** across them. A rule describes activity worth a person's attention,
such as a sensitive system being accessed, sign-ins failing over and over, or a device reaching out to a destination it should not. When a rule matches, 
the SIEM raises an **alert**.

That completes the vocabulary we will use:

=> An **alert** is a signal that a rule has flagged selected activity for a person to check.
=> An **incident** is a security problem that has been confirmed and needs handling.

The order matters. Activity happens as events, a rule can promote selected events into an alert, and only investigation can turn an alert into a confirmed incident, so an alert is always a question rather than a verdict.

**Answer the questions below**

1. What is the platform that collects logs from across the network and applies detection rules to them?

Ans : SIEM

2. Logs that come from a device itself, such as a laptop or server, are which kind of log source?

Ans : host

3. What does a SIEM apply to the collected logs to decide what needs a person's attention?

Ans : detection rules

4. What do we call a stored record of one or more events?

Ans : log


**Task : 3 From Events to Alerts**

The SIEM is collecting records and raising alerts, so let's work one. We met the vocabulary in Task 2: an event is something that happened,
an alert is raised when a detection rule matches activity worth a person's attention, and an incident is a security problem that has been confirmed. 
One alert can be based on a single event or on a pattern across several, and either way it is a question, not a verdict.


Each stage is narrower than the one before it, and something has to justify the step up. A detection rule turns an event into an alert,
and an analyst turns an alert into either an incident or a closed case.

The alert queue has a warning about McSkidy's generator:

**Time:         08:05
Source:       MCSKIDY-SOC
Destination:  HOUSE-GENERATOR
Alert:        Generator controller accessed**

Read on its own, "Generator controller accessed" sounds alarming. Before reacting,
McSkidy checks the one thing that can turn a frightening title into a routine one, the maintenance schedule:


**Daily generator status check: 08:05**

The time, the source and the destination all match the planned check. The event is real and the rule was right to flag it,
yet the context shows expected activity. McSkidy closes the alert and records why she closed it, which is exactly what the next shift needs to see.
Closing an alert with a stated reason is a result in its own right, not a failure to find something.

McSkidy found the answer in the maintenance schedule, not in the alert title. Let's choose **Expected activity** in Wareville Watch. 
The next alert will not be so tidy, because it concerns the Grid Training Centre and matches no schedule at all.

**Answer the questions below**

1. Before any detection rule matches it, what do we call the single generator controller access at 08:05?

Ans : event

2. Which context showed that the generator alert was expected?

Ans : maintenance schedule

3. Does an alert alone confirm that an incident has happened?

Ans : No


**Task : 4 Investigating the Blackout**

Wareville Watch now shows the alert that arrived as the town lost power:

**Alert:  Grid controller heartbeat lost
Asset:  GRID-TRAIN-01
Raised: 08:15**

A **heartbeat** is a small, regular message that tells a monitoring system that a device is still online.
The missing heartbeat explains why the alert appeared, but it does not explain what happened to the controller.

Let's follow the timeline. Read each row from earliest to latest:

Time	       Source	           Destination	              Result
08:11	    **GRID-TRAIN-01    	updates.wareville.local**	      Allowed
08:12	    **TBFC-LAPTOP-07	  GRID-TRAIN-01**	               Test account sign-in
08:13	    **GRID-TRAIN-01	    10.10.24.19**	                 Allowed (three connections)
08:14   	**GRID-TRAIN-01	    soc.wareville.local**	         Controller stopped sending its heartbeat

Wareville Watch also lists the destinations the grid controller is approved to reach:


**updates.wareville.local
soc.wareville.local**

A **test account** is an account that administrators use for checks and rehearsals, not day-to-day work, so we expect to see it sign in around planned maintenance.

The 08:12 sign-in from **TBFC-LAPTOP-07** gives us a lead, yet it proves less than it appears to. 
It does not show an unapproved action, and it does not tell us who was sitting at that laptop. 
We treat it as context that tells us where to look, and the decision rests on the other rows.

We work a timeline the way an analyst does, comparing each destination with the approved list and then looking at what happened next. 
The 08:11 update went to **updates.wareville.local,** which is approved, so it is routine.

The 08:13 connection went to **10.10.24.19**, a bare IP address that is not on the approved list. A name stands for an address, 
yet no record in the timeline ties this address to either approved name, and we therefore treat it as an unapproved destination.

The connection was made three times before the controller's heartbeat stopped one minute later at 08:14, 
and an unapproved destination followed straight away by a lost heartbeat is the sequence that needs our attention.

In Wareville Watch, pin the repeated connection to the unapproved destination and the heartbeat stopping immediately afterwards.

With those pinned, McSkidy has to decide what to do with the alert. Closing it would throw away a real lead. Declaring a confirmed attack
would claim more than the evidence proves, because the records show unusual activity but not who caused it or why.
The measured call is to **Escalate for investigation**, so choose that in Wareville Watch.

**Answer the questions below**

1. Which destination was not approved for GRID-TRAIN-01?

Ans : 10.10.24.19

2. What happened immediately after the repeated connections?

Ans : The controller heartbeat stopped

3. What should McSkidy do with the alert?

Ans : Escalate for investigation


**Task : 5 From Lead to Hand-off**

Escalating is not the end of McSkidy's job. Shifts change and cases pass between analysts, so the last thing she does is write a **hand-off**, a short note that lets the next person carry on without repeating her work.

A good hand-off keeps two things apart: what we **observed** and what we have **concluded.** The observation is the evidence in front of us, and we can state it plainly. The conclusion, meaning who did this and why, is not something the current evidence supports, so we leave it out rather than guess. Naming an attacker we cannot prove would send the next analyst chasing the wrong lead, and that is far harder to undo than saying nothing.

That gap is the difference between a lead and a confirmed incident. We can show that an unapproved destination was contacted three times and that the heartbeat stopped straight afterwards. We cannot yet show who made the connection, how they reached the controller, what travelled across it, or whether anything else was touched. Until those questions are answered, this is a strong lead and nothing more.

McSkidy's note records three things:

The **affected asset: GRID-TRAIN-01**
The **useful observation:** it contacted an unapproved destination three times before its heartbeat stopped
The **next action:** escalate for further investigation

Assemble that note in Wareville Watch and submit it to finish the patrol. It does not claim that this activity caused the wider Wareville blackout, because that cause is not established here. McSkidy has a lead rather than a final answer, and the next Blue Team lessons can follow it into network traffic, system logs and other evidence.

Once the hand-off is submitted, Wareville Watch closes the case and shows how the shift narrowed thousands of collected records down to one escalated alert. A flag appears alongside that summary, so let's submit it below to finish the room.

**What's Next?**

While McSkidy's lead passes to the next analyst, these free rooms take each part of her shift further:

SOC Fundamentals: How a Security Operations Centre runs, from its people and processes to its tools.
Introduction to SIEM: How a SIEM collects logs and raises alerts, in more depth than Wareville Watch.
Intro to Logs: What logs record and how host and network sources differ.
SOC L1 Alert Triage: How a first-line analyst works an alert from first look to decision.

**Thirsty for More?**

Enjoyed today's Advent of Cyber room? Keep your cyber learning journey going with a matching mobile exercise in the TryHackMe app! Check it out here.

**Answer the questions below**

1. At this point, is the grid activity a confirmed incident, or still a lead to investigate?

Ans : lead

2. Should the hand-off name who caused the activity?

Ans : No

3. Complete the patrol in Wareville Watch. What is the flag revealed on the case-closed screen?

Ans : THM{EV1DENCE_B4_CL41MS}




