**Day 2, Dec 2, 2026
Room Name : Key Under the Mat
Save Wareville from weak passwords on the elves’ accounts.**


**Task 1 : Introduction**

**The Story**

Task banner for day 2

McSkidy's SOC dashboard had been blinking non-stop since dawn. Dozens of alerts poured in overnight, but one alert made her stomach drop: unauthorised access confirmed on SleighTrack, the town's mission-critical gift-tracking system. Someone had walked straight into multiple elf accounts and tampered with shipment routes for three entire regions. If this was not contained fast, Christmas deliveries would be thrown into chaos.

McSkidy reacts in shock to her SOC monitors showing compromised elf accounts, a hooded attacker unlocking a gift, and alerts across a world map.

McSkidy started investigating and the picture became painfully clear. The compromised accounts all shared one thing in common: truly terrible passwords. Elf Frosty's password was snowflake123. Elf Jingle had gone with santa. Elf Tinsel, perhaps the most creative of the bunch, chose wareville1. Not a single one of these passwords would have slowed down even the most amateur attacker.

With the immediate incident contained, McSkidy turns to you. Before the team can draft training materials to teach stronger password policies for every elf in Wareville, you need to understand exactly why those passwords failed and what makes a password truly strong.

**Learning Objectives**
By the end of this room, you will be able to:

Understand what makes a password weak or strong.
Build a strong password using known best practices.
Understand password managers and multi-factor authentication (MFA).

**Task 2 : What makes a password weak **

Whether you are a human or an elf, there is one thing we all have in common: we do not like making things complicated. We gravitate towards shortcuts, repeat what is familiar, and reuse what worked before. That instinct serves us well in daily life, but in cybersecurity, it is a disaster. The same habits that make passwords easy to remember are precisely what make them easy to crack.

A weak password is one that an attacker can guess, crack, or find with minimal effort. Weak passwords tend to share a handful of predictable traits, and recognising these traits is the first step towards building better ones.

Most common password errors: keyboard patterns, personal data, dictionary words, password reuse and poor storage.

Think of it this way: using a common password is like locking your front door but leaving the key under the welcome mat. It is the first place an intruder will look. The table below shows several example weak passwords and explains why each one fails:

**Password	Why It Is Weak** 

123456	Simple numeric pattern; #1 most common password globally.
password	A literal dictionary word; appears on every attacker's list.
sarah1990	Contains a first name and birth year; easily guessed using social media data.
qwerty	Keyboard walk pattern; well-known and instantly crackable.
iloveyou	Common phrase; appears in the top 20 leaked passwords every year.
Fluffy99	Likely a pet name plus a number; personal info combined with a short length.
How Attackers Get a Password

You now know what makes a password weak. The next logical question is: how do attackers actually exploit those weaknesses? Understanding the attacker's playbook will help you understand why certain password practices matter so much. Below are three common methods attackers use:

**Attack Type	How It Works	What It Exploits**

Brute Force	Tries every possible character combination systematically	Short passwords with limited character variety
Dictionary Attack	Tests a pre-built list of common words, phrases, and leaked passwords	Dictionary words, common substitutions, predictable patterns
Credential Stuffing	Reuses stolen username/password pairs across multiple services	Password reuse across accounts
Consider the weak passwords from the previous section. A password like 123456 would fall to a brute-force attack in under a second. A password like password would be one of the first entries in any dictionary attack list. And if Elf Frosty used snowflake123 on both SleighTrack and his personal email, a single breach compromises both accounts through credential stuffing.

**Answer the questions below**

1. Which attacker technique reuses the same leaked password across multiple services?

Ans : Credential Stuffing

2. What is the name of the error users make when they create passwords such as: qwerty, tyuiop?

Ans : Keyboard walk pattern


**Task 3 : Apassword nobody can guess**

Building a Strong Password
With a clear picture of how attacks work, you are now ready to learn what actually makes a password strong. The good news is that the principles are straightforward and easy to apply.

Image showing what makes a password strong.

As the diagram shows, a strong password rests on three ideas: it's long, it's hard to predict, and it's used in only one place. Instead of just listing rules, let's watch them in action. We'll start with a terrible password and fix it one step at a time, so you can see exactly what each change does.

Our starting point:dragon password.

It's a single dictionary word, it's short, and it sits near the top of every leaked-password list. An attacker's tool would guess it almost instantly. Let's fix it.

**Step 1: Make It Longer**

Length is the single most important thing you can do. Every character you add multiplies the number of combinations an attacker has to try, so a longer password gets harder to crack very quickly. Let's turn our single word into a handful of words.

dragoncastlefirekingdom password.

Already a massive improvement. But we can do better, because right now these words have a problem.

**Step 2: Make It Unpredictable**

Those four words are all related, exactly the kind of pattern an attacker expects. Length only helps if the attacker can't guess the shape of your password. Predictable choices undo a lot of that benefit.

The fix is to use words that are random and unrelated to each other, ideally picked by a tool or by rolling dice, not chosen by you. When we pick words ourselves they "feel" random, but usually aren't, because our brains lean towards familiar associations.

marbletrumpetcactusrailway password.

Now there's no theme, no logic, and nothing an attacker can predict, but you can add a last piece of complexity.

**Step 3: Sprinkle In Some Complexity**

Adding a few numbers or symbols raises the bar a little further and satisfies websites that demand them. We'll use symbols as separators between the words, add numbers and special characters:

m4rbl3-Trump3t-c4ctu5-r4i1W4y@#! password.

Just don't rely on this alone. Predictable swaps like turning password into P@ssw0rd! don't fool modern cracking tools, because they try those substitutions automatically. Complexity is the finishing touch; length and randomness do the heavy lifting.

**Answer the questions below**

1. What is the most important best practice you should use in a password?
Ans : Length

**Task 4 : Managing and protecting Password**

**Password Managers and the Reuse Problem**

McSkidy's investigation revealed the real danger: the elves were reusing the same weak passwords across SleighTrack and their personal accounts. One breach, and an attacker walks into everything.

That's the number-one real-world password mistake. It's like using the same key for your house, your car, and your office. Lose it once and everything is open. When one site is breached, attackers take the leaked password and try it everywhere else.

**The fix: a password manager:**

Image showing the benefits of password managers.

A password manager is a secure vault. It generates a unique, random password for every account and stores them all. You remember just one, your master password, and it handles the rest: filling in logins, creating new passwords, warning you if one leaks.

Depending on your needs, you may want to use an online password manager like 1Password that stores passwords in a cloud, or go with an offline version that keeps your passwords in a local file in your machine like KeePass.

**Multi-Factor Authentication (MFA)**

Strong, unique passwords already put the elves ahead of most people. But even a perfect password has one weakness: it's something you know, and anything you know can be stolen.

Picture an elf typing a flawless 30-character passphrase into the SleighTrack login, except the page is fake. Some elves got their credentials leaked through a phishing site built to look identical to the real one. The attacker now has the password, and the account is theirs, regardless of the password complexity.

Multi-Factor Authentication (MFA) closes that gap. It asks you to prove who you are with two or more factors from different categories:

**Something you know: your password or PIN.
Something you have: your phone, an authenticator app, or a hardware key.
Something you are: your fingerprint or face.
Steal one factor and you're still locked out, because you're missing the others.**

Image showing how multi-factor authentication works.

**Answer the questions below**

1. What is the name of the password you can't forget when you are using a password manager?

Ans : master password

**Task 5 : Save Wareville Password**

Now that you know what password security is, McSkidy asked Elf Robin, a friendly hacker from Wareville, to help you spot the problems in the elves' passwords.

Elf Robin created PassSec, a game that walks you through how attackers exploit weak passwords and how defenders stop them. After completing each mini challenge, you will receive a flag to answer the questions.

Screenshot of PassSec game.

Open the static site by clicking the View Site button below, solve the challenges, and help the elves at Wareville to have better passwords!

Static site connection card.


If you want to explore password security further, here are two rooms worth checking out:

Red team perspective: Learn how brute force attacks work in Enumeration & Brute Force.
Blue team perspective: Learn how to analyse phishing emails and spot attempts to steal user credentials in Phishing Analysis Fundamentals.

**Answer the questions below**

1. What is the flag for The Break-In challenge?

Ans : THM{Ch3ckl1st_B34ts_H4ck3rs}

2. What is the flag for The Stalker's Notebook challenge?

Ans : THM{Y0ur_P0st5_4r3_Clu35}

3. What is the flag for The Spare Key challenge?

Ans : THM{MFA_St0ps_Br34ch3s}






