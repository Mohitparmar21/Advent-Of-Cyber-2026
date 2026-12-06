**Day 5 Open House
Every personalised phishing email started with information somebody left out in the open. Learn to find it the way an attacker would.**

**Task : 1 Everybody Got the Same Email**

**The Story**

Something about that phishing email has been bothering McSkidy all morning. It wasn't a generic scam. Every single person in Wareville got one, and every single one was different. The baker's mentioned her bakery by name. The harbourmaster's knew which boat he owned. The whole town clicked because every email read like it had been written by someone who actually knew them.

Nobody broke into anything to learn all that, and McSkidy is fairly sure the bandits never had to. She thinks the town simply handed it over, one page and one post at a time, and nobody noticed. There is one way to find out, so she opens a browser and starts looking at Wareville the way an attacker would.

**Learning Objectives**

Understand what OSINT is and why attackers start there
Find pages a website did not intend you to visit
Read the hidden details stored inside a file
Follow a username to the person behind it


**Task : 2 Looking Up Wareville**

**Nothing Was Stolen**

"Right. If I were them, where would I start?" she asks the empty SOC hall.

Not with hacking. That comes later, and often it never comes at all. An attacker's first move is usually to sit and read, because there is an astonishing amount of information about people and organisations sitting in plain sight, free to anyone who bothers to look.


Theory: **OSINT** stands for **Open Source Intelligence**. "Open source" here has nothing to do with software; it just means the information is out in the open and free for anyone to access. Reading someone's public profile is OSINT. Looking up a company's staff page is OSINT. No hacking, no passwords, no laws broken. That is exactly what makes it so useful to attackers, and so hard to spot: the target never even knows you were looking.

"So they didn't steal anything to write those emails," she realises. "They just did their homework."

She starts where anyone would start, with the town's own newspaper.

**The Town Notice Board**

Open Firefox on the AttackBox and go to **http://MACHINE_IP**. That is the public website for the Wareville Gazette, and it looks exactly like every small-town newspaper site you have ever seen.

Have a click around. Most of it is what you would expect, but open the Our Team page and stop there. It lists everyone who works at the paper, their job title, and their work email address.

"Names, roles, and the email format all on one page," she mutters. "I could write a convincing email to any one of these people in about thirty seconds."

That is the thing about a staff page. Nobody publishing it is doing anything wrong; it is genuinely useful for readers. But an attacker reads it as a shopping list. Once you know that Wareville emails look like **firstname.lastname@gazette.thm**, you can reach anyone in the building without ever needing to be told their address.

**The Page Nobody Linked To**

"That's the front door," she says. "Now, what did they leave round the back?"

Theory: Most websites have a file called **robots.txt** sitting at the root of the site. It is a polite note to search engines like Google, listing the pages the site owner would rather not have appear in search results. Two things to know about it. First, it is public, and you can read it just by visiting it. Second, "please don't index this" is not the same as "you can't go here". It is a note asking search engines to look away, and nothing more.

Visit **http://MACHINE_IP/robots.txt** in the browser. You will get a short, plain text file.

Read the line beginning **Disallow:**. That is a path on the website, and there is no link to it anywhere on the Gazette's pages. Type that path onto the end of **http://MACHINE_IP** in the address bar and press enter.

"Well. Hello."

The page loads perfectly. It was never hidden; it was just never linked, and someone assumed that was enough.

**The Report That Talks Too Much**

The hidden page has a document on it, an old annual report, free to download. Save it to the machine.

"A PDF," she says flatly. "People always forget about the PDFs."

Theory: Every file quietly records information about itself, called **metadata**. A photo remembers the camera that took it, the date, and sometimes the exact GPS location. A document remembers the program that made it and, very often, the account name of the person who wrote it. None of this shows on screen when you open the file. It is written automatically, and almost nobody publishing a file knows it is in there.

The tool for reading it is **exiftool**, and it is already installed on the AttackBox. Firefox saves downloads to **~/Downloads**, so switch to the AttackBox terminal and run **exiftool** followed by the path to the file.

root@attackbox:~# **exiftool Downloads/WarevilleGazetteAnnualReport2025.pdf**

The output above is trimmed. Run it yourself and look for the **Author** line. It is not a person's name. It is a username, the one whoever wrote this report uses to log in to their computer.

"And there it is," she says.

**One Name, Everywhere**

A username feels like a small thing to find. It is not.

**Theory**: Hardly anyone invents a fresh username for every website they join. People pick a handle they like and reuse it for years, across social media, forums, gaming accounts, and work systems. So one username found in one place becomes a thread you can pull. Search for it everywhere and you start collecting the same person's accounts, one after another. There are tools that automate this, such as **Sherlock** and **WhatsMyName**, which check a single name against hundreds of sites at once.

Take the username from the report and search for it on the Gazette site. It turns up on that unlinked page you found earlier, next to a real name, a job title, and a short personal bio the author wrote about themselves.

"So now I've got a name, a face, a job, an email address, and whatever they felt like sharing in their bio." She sits back. "That's a phishing email. That's exactly how you'd write one that works."

None of it was hidden. Not one piece of it.

**Answer the questions below**

1. What is the name of the file that tells search engines which pages to skip?

Ans : robots.txt

2. Which username is stored in the report's metadata?

Ans : jfrostwood

3. Which member of Gazette staff does that username belong to?

Ans : Jamie Frostwood


**Task : 3 What the rown gave away**

Nobody in Wareville did anything reckless. The Gazette published a staff page, because newspapers do. Someone uploaded an old report without thinking about what was buried inside it. Someone else used the same username they have used since school. Every one of those decisions was perfectly reasonable on its own.

Together, they wrote the email that emptied the town.

"You can't patch this," she says. "There's no update that un-publishes a staff page."

That is what makes OSINT different from the vulnerabilities covered later in the event. The only real defence is knowing what you are putting out in the first place, stripping the details out of files before publishing them, and treating anything posted online as out of your hands the moment it goes up.

"Right." She stands up. "I know how they got in. Now let's find out who they are."

