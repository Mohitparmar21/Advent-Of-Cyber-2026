**Day 10 : Let Myself In
Learn how attackers use SQL injection to bypass logins, and how to prevent it.**

**Task : 1 Introduction**

**Day 10 : The Story**

It started with an email. A too-good-to-be-true holiday giveaway (a fully paid December off, courtesy of the boss) landed in every inbox in Wareville at once. The whole town packed their bags and left. Every last resident, except McSkidy.

Now she's holding the fort alone from her SOC hall, the nerve centre where every one of the town's systems reports in. She's spent weeks tracking the crew behind the breaches and alerts across Wareville, and by now she knows them by name: the GET Bandits, the web application hackers. Their tricks, their timing, their taste in targets, she's logged all of it.

Which is why the alert now flashing on her board makes her sit forward. The Bandits' signature has surfaced again, this time against the Bank of Wareville Admin Portal: the same move they always open with, an authentication bypass that passes straight through the login page without a valid password. And they didn't just knock and leave. They got in, and they left a stash of their own files sitting on the dashboard behind that login.

McSkidy grins. If the Bandits' files are there for the taking, she's going in after them the exact same way they did. No key. No password. Time to sneak past the front door.

**Learning Objectives**

Understand what an authentication bypass is and why login pages are prime targets
Understand what SQL injection is and why it's dangerous
Bypass a login using a basic SQL injection payload
Understand how parameterised queries prevent SQL injection

Deploying the Site
Click the green View Site button at the top of Task 2. The Bank of Wareville portal will load in the split-screen view on the right.


**Task 2 : Breaking In**

**What Is an Authentication Bypass?**

Almost every serious application puts a login in front of the good stuff: admin panels, customer records, payment systems. That login is the front door, and an authentication bypass is any trick that gets an attacker through it without valid credentials. No stolen password, no leaked key, just a flaw that convinces the application you're already allowed in.

It's one of the first things attackers reach for, because the payoff is so big. Slip past a single login and you often land straight in an admin account, with everything behind it laid bare. That's why broken authentication has earned its own place in the OWASP Top 10.

There are many ways to open that door. A few of the classics:

**Default or weak credentials:** leftover accounts like **admin / admin** that nobody ever got around to changing.
**Logic flaws:** browsing straight to a page that forgets to check whether you logged in, or tampering with a value like **isAdmin=false** on its way to the server.
**Session and token tricks:** guessing, replaying, or forging the cookie or token the app uses to remember who you are.
**SQL injection:** feeding the login form input that rewrites the database query behind it, so the query approves you anyway. This is our focus today.

And these aren't just classroom exercises. In 2022, a flaw in F5's widely used BIG-IP gear (CVE-2022-1388) let unauthenticated attackers skip the login on its management interface entirely, while the humble **' OR 1=1 --** login bypass has been turning up in real breaches for over two decades. If that string looks like gibberish right now, don't worry. We'll break it down piece by piece in the very next section.

In this room, we'll put McSkidy's skills to work and run an SQL injection to walk past the Bank of Wareville's login, exactly the way the GET Bandits did. Learning their move from the inside is the best way to understand it, and to work out how to shut it down.

**What Is SQL Injection?**

Most web apps store their data (usernames, passwords, account balances) inside a **database**. To talk to that database, they use a language called **SQL (Structured Query Language).**
When you log in, the application usually takes what you typed and drops it straight into a SQL query. A typical login check looks something like this:

**SELECT * FROM users WHERE username = 'mcskidy' AND password = 'letmein';**

If the database finds a matching row, you're in. Simple enough.

The trouble starts when the app trusts your input a little too much. If it doesn't **sanitise** what you type (clean and check your input so it can't be treated as code), you can smuggle your own SQL into those fields and rewrite what the query actually does. That's **SQL injection.** It's consistently one of the most common and most damaging web vulnerabilities around, capable of leaking whole databases or handing over accounts that were never yours.

Imagine typing **' OR 1=1 --** into the username box. To see why that works, let's read the query the way the database does.

Normally, the login asks the database for one specific thing, a row where the username and the password both match what was typed:

**SELECT * FROM users WHERE username = 'mcskidy' AND password = 'letmein';**

Our input rewrites it into this:

**SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';**

Piece by piece, here's what we've done:

**username = '':** the opening ' we typed closes off the username early, leaving it empty.
**OR 1=1:** the important bit. **1=1** is always true (a tautology), and joining it with **OR** makes the whole condition true regardless of the username or password.
**-- ' AND password = '':** the **--** starts a SQL comment, so the database throws away everything after it, the password check included.
 
So instead of "find the user whose username and password both match", the query now reads as "find any user where the username is empty or where 1=1", and since 1=1 is always true, that matches every row in the table. The app sees rows come back, assumes the login succeeded, and waves you straight through. That's an authentication bypass in action: no password needed, just a quote dropped in the right place.

Now that we know how SQL injection works, let's help McSkidy use it to slip past the Bank of Wareville's login page.

**Accessing Bank of Wareville's Admin Portal**

Take a look at the login portal in the split-screen view. It's a tidy little admin login: a username field, a password field, and one detail the Bank of Wareville's developers really shouldn't have shipped to production. That detail is a **Query Preview** panel that shows the exact SQL query being built in real time as you type.

For McSkidy, that panel is basically an unlocked window. Type something ordinary into the username and password fields first, and watch where your input lands inside the query.

**Tip:** That preview panel is your single best clue. Every time you change your input, watch how the query changes with it, and pay special attention to the quotes wrapped around your text.

**Picking the Lock**

Ready to try the handle? Keep these ideas in mind:

Look closely at where your input sits inside the query. Those quotes around it are what you'll want to break out of.
Remember what we learned about tautologies: a condition that is **always true**.
SQL comments (--) are wonderfully handy for making the database ignore the rest of a query, such as a password check you'd rather it just skip.
Experiment. Try your ideas in the username field, the password field, or both, and let the live preview tell you the moment you've broken the query's logic.

**You're In!**

Get it right and the portal swings open onto the **admin dashboard.** Front and centre is your **flag**, proof McSkidy made it past the front door.

But the real prize is the intel waiting inside: the GET Bandits' **Operation Files**, a log of the endpoints the crew has been hitting across Wareville, from the Town Hall records to the TBFC portals. It's exactly the intel McSkidy needs to stay a step ahead and work out where they'll strike next.

**How the Bank Should Have Built It**

Once you're in, the dashboard also lays out a side-by-side comparison of the **vulnerable query** and a safer one built with **parameterised queries**, a look at how this whole break-in could have been prevented.

The idea is simple but powerful: with parameterised queries (also known as **prepared statements**), user input is always treated as data, never as executable SQL code. McSkidy's **' OR 1=1 --** would just be stored as a very odd username, not run as a command. You can read more in the OWASP SQL Injection Prevention Cheat Sheet.

**Wrapping Up**

And just like that, McSkidy is inside. No password required. The Bank of Wareville left the front door unlocked, and a single well-placed quote was all it took to walk right in. Intel secured, she slips back to the SOC hall to plan her next move. The GET Bandits still have no idea who they're up against.

Want to go deeper into detection, data extraction, and the other flavours of SQL injection? Have a look at the SQL Injection Introduction room next.


**Answer the questions below**

1. What type of vulnerability allows an attacker to manipulate SQL queries through user input?

Ans : SQL Injection

2. What is the flag displayed on the admin dashboard after successfully bypassing the login?

Ans : THM{SN34K3D_P45T_TH3_FR0NT_D00R}

3. What type of SQL query defence treats user input as data rather than executable code?

Ans : Parameterised Queries

4. In SQL, what is the name for the -- sequence that tells the database to ignore the rest of a line?

Ans : Comment



