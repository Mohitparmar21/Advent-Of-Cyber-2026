**Day 8 Behind Every Door
Learn directory brute-forcing with Gobuster to take control of a website**

**Task : 1 Introduction**

**The Story**

McSkidy has been watching the GET Bandits' pattern for a few days now. Every target so far has had one thing in common: a website. Echo and Techo don't kick down doors; they click around websites until they find the one door nobody remembered to lock.

Their next target looks like it's The Wareville Gazette, the town's local newspaper site. Before the bandits get there first, McSkidy wants to check the Gazette's website herself and see what's hiding behind the homepage.

She's brought you into her SOC hall to help. Today, you're learning the trick the bandits use to find pages that were never supposed to be found.

You don't need any previous experience for this room. If you've never opened a terminal (a text window for typing commands) before, that's completely fine; every command you'll type is explained before you type it, and exactly why you're typing it.

**Learning Objectives**

By the end of today, you'll be able to:

Explain what a "hidden" web page or folder actually is
Understand what directory brute-forcing means
Use a real brute-forcing tool to discover hidden pages on a website
Find an exposed configuration file and use it to log into an admin panel


**Task : 2 What Is a Hidden Folder, Really?**

Think about the last time you organized a filing cabinet, or a phone full of photo albums. You don't dump everything into one giant pile; you sort things into folders. One folder for "Holiday Photos," another for "Bills," another for "Recipes." Inside each folder, there are individual files.

A website works the same way behind the scenes. The homepage you see is just one file. Click "About Us" or "Contact," and you're really just opening a different folder on the same web server, the same way you'd open a different folder on your own computer.

Illustration of four labeled doors in a hallway representing website pages.

**Not Every Folder Has a Sign on the Door**

On a real filing cabinet, every folder usually gets a label. Web developers don't always label everything for the public to see.

Imagine a school with hundreds of rooms. Most doors have a sign: "Library," "Cafeteria," "Gym." Somewhere in the building there's also a staff-only supply closet with no sign at all, because staff assume nobody but them would ever try that door. The room is still there. It still opens if you turn the handle. Nobody just labelled it for visitors.

Websites have supply closets too: an admin login page, a folder of backup files, a settings file a developer forgot to delete. None of these are linked anywhere on the homepage, but the address still works if you type it in directly, the same way that closet door still opens if you try the handle.

**So How Do You Find a Door With No Sign?**

You could try guessing addresses one at a time, like /admin, /staff, /backup, typing each one into your browser and seeing what happens. That works, but it takes forever if you want to try a few thousand guesses.

This is the trick the GET Bandits use, and it has a name: directory brute-forcing. Instead of guessing one folder name at a time, you use a tool that automatically tries thousands of common names in seconds and tells you which ones exist.

Picture handing a friend a list of the thousand most common closet names schools use, then having them run down the hallway and try every door on the list for you. Most doors won't open. You only care about the ones that do.

**Not All Guessing Is the Same**

The friend running down the hallway with a list of common closet names is doing what's called a dictionary attack: trying the guesses most likely to work first, based on a list of realistic names. This is the kind of brute-forcing Gobuster does with a wordlist, and it's exactly what you'll do in Task 3.

There's also a slower, more stubborn method called pure brute-force. Picture a bike lock with a 4-digit combination. Instead of guessing likely codes, you try every single combination in order: 0000, 0001, 0002, all the way to 9999. It takes far longer, but it's guaranteed to work eventually, even if the real code was never on anyone's list of "likely" numbers.

Most real-world tools, including Gobuster, default to the dictionary approach because it's faster and it works often enough. Save pure brute-force for when a dictionary attack comes up empty.

**Answer the questions below**

1. What do we call it when a tool automatically tries thousands of possible folder or file names on a website to find ones the developer didn't link publicly?

Ans : directory brute-forcing


**Task : 3 Brute-Forcing the Wareville Gazette**

As discussed in Task 1, open http://MACHINE_IP in your browser. You'll see the Gazette's homepage: news articles, a search bar, nothing unusual. There's no link anywhere to a login page or an admin panel. As far as a normal visitor can tell, none exists.

McSkidy isn't convinced. Every site like this needs some way for staff to publish articles. That means a hidden door exists somewhere. We have to find it.

**Meet Your Tool: Gobuster**

We're going to use a tool called Gobuster. Think of Gobuster as the friend from Task 2 who runs down the hallway checking every door on a list for you, except it can check hundreds of doors per second.

To do its job, Gobuster needs two things:

What Gobuster needs	What it does
A target website	"Which building are we checking?"
A wordlist	"Here's the list of door names to try"
A wordlist is a text file with one folder or file name guess per line, like **admin, login, backup, config.** Security professionals maintain huge, ready-made wordlists of the most common names developers use, so nobody has to invent one from scratch.

**Opening Your Terminal**

In the attached AB, if a terminal window isn't already open on your machine, look for a terminal icon and click it. A dark window with some text and a blinking cursor will appear, that's completely normal. It won't do anything until you type a command and press Enter, so there's nothing you can accidentally break just by having it open.

**Running the Search**

In your terminal, type the following exactly as written, then press Enter:


gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt
Breaking that down in simple terms:

gobuster dir - search for hidden folders and files
-u http://MACHINE_IP - here's the website to check
-w /usr/share/wordlists/dirb/common.txt - here's the list of names to try
Gobuster runs down the list, trying each name in turn, and prints a result every time it gets a real answer back instead of "page not found." Here's what that looks like:


Example Terminal
root@ip-10-82-71-222:~# gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://MACHINE_IP
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/wordlists/dirb/common.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.6
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/.hta                 (Status: 403) [Size: 278]
/.htpasswd            (Status: 403) [Size: 278]
/.htaccess            (Status: 403) [Size: 278]
/admin                (Status: 301) [Size: 314] [--> http://MACHINE_IP/admin/]
/index.html           (Status: 200) [Size: 5548]
/server-status        (Status: 403) [Size: 278]
Progress: 4614 / 4615 (99.98%)
===============================================================
Finished
===============================================================

If nothing happens or you get an error: double-check you typed the command exactly as shown, even one missing space stops it from working. This happens to everyone the first time. It isn't a sign you've done something wrong.

**Reading the Results**

Once it finishes, you'll see a short list of results. Each one comes with a status code, but you only need to recognize a couple of them today:

Status code	What it means
200	Found it, and it's open; this is a real page you can visit
301	Found it, but it redirects somewhere else; still worth a look
403	Found it, but it's locked. Interesting, but not somewhere we can get into today
Ignore anything you don't recognise from that list for now. One result should stand out from the rest: a folder that returns a working page instead of an error. That's our hidden door. In our case, we found **/admin** with status code **301**, which means there is something worth a look.

Visit the address in your browser. You should land on a login page for the Gazette's admin panel, the page the GET Bandits are hoping nobody else finds first.

The Login Page Needs a Password
Finding the door is only half the job. We still need the key. Run Gobuster again, but this time look specifically for exposed files rather than folders, since developers sometimes leave configuration files sitting in the open by mistake.


gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt -x env
The new **-x env** flag tells Gobuster to also try every name on the list with **.env** stuck on the end, like config.env or **backup.env**. Files like this are small settings files that many websites use behind the scenes to store things like database logins and admin passwords, so the website's own code can read them automatically. They're never meant to be opened by a visitor's browser, but if one is sitting in a public folder, nothing stops it from being opened like any other file.

This time, one new line shows up that wasn't there before:


Example Terminal
root@ip-10-82-71-222:~# gobuster dir -u http://10.82.108.149 -w /usr/share/wordlists/dirb/common.txt -x env
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://10.82.108.149
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/wordlists/dirb/common.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.6
[+] Extensions:              env
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/.htaccess.env        (Status: 403) [Size: 278]
/.htpasswd            (Status: 403) [Size: 278]
/.htaccess            (Status: 403) [Size: 278]
/.hta                 (Status: 403) [Size: 278]
/.htpasswd.env        (Status: 403) [Size: 278]
/.hta.env             (Status: 403) [Size: 278]
/admin                (Status: 301) [Size: 314] [--> http://10.82.108.149/admin/]
/config.env           (Status: 200) [Size: 76]
/index.html           (Status: 200) [Size: 5548]
/server-status        (Status: 403) [Size: 278]
Progress: 9228 / 9230 (99.98%)
===============================================================
Finished
===============================================================

that new **config.env** line only shows up now, with the **-x env** flag turned on, it's a file, not a folder, so the first scan could never have found it.

Reading the Leaked File
Visit the **config.env** file's address directly in your browser by entering the URL **http://MACHINE_IP/config.env**. You'll see its raw contents in plain text, no login required.

Somewhere in that file are lines that look like **CMS_USERNAME= and CMS_PASSWORD=**, each followed by a value. That's the login McSkidy needs.

**Getting In**

Go back to the admin panel you found earlier. Log in using the username **admin** and the password you just found in the **config.env** file.

**How Real Companies Protect Against This**

The GET Bandits only got this far because a hidden page existed and nobody protected it. Real companies avoid this by:

Never relying on a page being "hidden" as protection. If it exists, assume someone will eventually find it.
Putting a proper login in front of anything sensitive, like an admin panel, so finding the page isn't the same as getting in.
Removing leftover config and backup files once they're no longer needed, instead of leaving them sitting in a public folder.
Watch for this kind of scanning activity, since a real directory brute-force creates a recognisable pattern of rapid requests that a defender like McSkidy can spot.

Thirsty for More?

Enjoyed today's Advent of Cyber room? Keep your cyber learning journey going with a matching mobile exercise in the TryHackMe app! Check it out here.

**Answer the questions below**

1. What is the path of the hidden admin panel that Gobuster discovered?

Ans : /admin

2. What is the admin password disclosed in the config.env file?

Ans : Gazette2026!

3. What is the flag value after logging in to the admin panel's dashboard?

Ans : THM{WEBSITE_HACKED001}

