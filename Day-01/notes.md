Day 01 – Who's Home?

The Story

Task banner for day 1

McSkidy stops and takes a deep breath. She has managed to regain access to her SOC (Security Operations Centre), but it seems her worries were true... she's HOME ALONE! With everyone gone, she would expect the cyberspace across Wareville to be silent, but that's not quite the case. From her SOC she has detected signs that she's not quite alone here. This could mean either one of her townspeople also did not fall for the suspicious holiday offer, or... we have an unwanted guest in Wareville. One that means the town harm, and McSkidy is the only one able to stand in their way. Time to get your detective hat on, or a Santa hat if you wish; it is Christmas after all. Whatever you're sporting on your head, it's time to put it to use and figure out who's active by assessing User Accounts. However, before we discuss user accounts we must first understand operating systems.

Learning Objectives
By the end of this room, you will be able to:

Understand what an operating system does and why it keeps track of user accounts.
Tell the difference between standard user and administrator accounts, and explain how groups and built-in accounts fit in.
Use Local Users and Groups and Event Viewer to review accounts, account creations and logins.
Spot a suspicious account and disable it.
Operating Systems
In our prologue we helped identify which hardware is good for what task. Well, hardware can't do much on its own; something needs to tell it what to do. That's the job of the operating system (OS), the software that sits between you and the hardware. Every time you open an app or save a file, you're asking the OS, and the OS makes it happen.

Common operating systems you may be familiar with include Windows, macOS and Linux (very important in the world of cyber security; stick with your AoC journey to learn more!). McSkidy's workstation runs on an OS called ElfOS, exclusively available in Wareville, but it's closest to Windows, so our examples will be from Windows.

The OS keeps a list of everyone allowed to use the machine, checks who you are when you log in and controls what you can access. Each person on that list has a user account, and if someone is on the Wareville Workstation who shouldn't be, their account is where we'll find them.

1. What tells hardware what to do?
Ans :- Operating System

User Accounts
A user account is your ID badge for a computer. It's made up of a username (who you are) and a password (proof that it's really you). Each account also gets its own files, settings and desktop, so one person's stuff stays separate from everyone else's.

One thing worth knowing: accounts don't disappear when people leave. Wareville may be empty, but every resident's account is still sitting on the Wareville Workstation. Any one of them could be used by someone who shouldn't have it, which is exactly why McSkidy needs to check them.

Not All Accounts Are Equal
Not everyone gets the same ID badge when signing up. On Windows, there are two main types of account:

Standard users get an account which can use apps and manage their own files, but can't change how the machine is set up.
Administrators get the master key. They can install software, change settings, and create, change or disable other accounts.
What decides which account you get? Groups. Windows puts accounts into groups: standard users go in the Users group, and admins go in the Administrators group. Give someone the master key who shouldn't have it, and they can do almost anything to the machine.

Windows also comes with a couple of built-in accounts, Administrator and Guest, which exist on every machine. Administrator is meant for setup and recovery and Guest for occasional visitors; both are usually left unused or disabled, so if one of them is suddenly busy, that's worth a closer look. Accounts which are inactive or considered malicious should be disabled.

image showcasing account disabling

Checking the Accounts
Windows gives administrators two useful tools for keeping an eye on accounts.

Local Users and Groups shows every account on the machine.

Image showing how to access view user accounts

Open an account's Properties to see:

General: account details, and the Account is disabled checkbox, which disables an account without deleting it.
Member Of: which groups the account belongs to, which tells you whether it's an admin.
Image showcasing Member Of

Event Viewer is the machine's diary. Windows records important events as they happen, each with an Event ID. Two are worth knowing today:

4720: a user account was created
4624: an account successfully logged in
An image showcasing event IDs

Between these two tools, you can find out who has access, what they can do, when their account appeared and when they last logged in. That's everything McSkidy needs to find her unwanted guest.

Answer the questions below. 

1. Which group gives an account full control of a Windows machine?
Ans : Administrators

2. Which tool shows a record of events on a Windows machine?
Ans : Event Viewer

3. What Event ID shows a successful login?
Ans : 4624

Before moving forward, review the questions in the connection card shown below:

Connection card for static site

Click the green View Site button to access the Wareville Workstation. Click Power On and McSkidy will log in to her admin account. The workstation runs ElfOS, which works just like Windows and uses the same Event IDs.

McSkidy in detective outfit ready to solve the mystery

Your job is to find the account that shouldn't be there. Follow the steps below.

Step 1: Who Has Access?
Double-click Local Users and Groups on the desktop. The Users folder lists every account on the machine.

Step 2: Who Are the Admins?
Click the Groups folder, then double-click Administrators to see its members. These accounts hold the master key.

Step 3: Who's New?
Double-click Event Viewer on the desktop. The Security log opens by default. Click Filter Current Log..., type 4720 in the Event ID box and click OK. You'll now only see accounts being created. Click each event to see who created which account in the details pane underneath, and note down each new account name.

Step 4: Who Was Active Last Night?
Click Filter Current Log... again, change the Event ID to 4624 and click OK. Wareville emptied at 18:00 on 30 Nov, so any login between then and McSkidy's own login at 08:00 on 1 Dec happened last night. Click each one and note down the account name.

Note: the lab shows dates as day/month, so 01/12/2026 is 1 December 2026, not 12 January.

Step 5: Check the Alibis
Every account you noted in Steps 3 and 4 is a suspect. Open the Notice Board and Mail from the desktop, and look for a good reason for each suspect to be there. If a suspect has a good reason, they're innocent. The one with no explanation at all is our unwanted guest.

Step 6: Lock Them Out
Back in Local Users and Groups, double-click the suspicious account. On the General tab, tick Account is disabled and click Apply. If you pick the wrong account, don't worry: you'll get a warning and it will be switched back on. Pick the right one and you'll get the flag!

Got some free time? Snoop around the workstation and you can find out how this malicious user got admin access in the first place. Spoiler: the root cause is related to passwords! Come back tomorrow to learn all about password security.

Answer the questions below

1. Who is the Employee of the Month?
Ans : Vihari    

2. Who is the new intern?
Ans : Buzz

3. What is the flag you receive after disabling the imposter's account?
Ans : THM{b3tt1_d4ngs_l0ck3d_0ut}    

 My Key Takeaways

- Learned the basics of Operating Systems.
- Understood different types of user accounts.
- Explored useful Windows commands.
- Learned how Event Viewer records system activities.
- Understood why monitoring user accounts is important for cybersecurity.



 Day 1 Completed!

A good start to Advent of Cyber 2026. Learned some useful Windows basics and understood 
how user account information can help during a security investigation.


