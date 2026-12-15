

**Day : 14 The Pickpocket**
**See how an info stealer lifts saved browser passwords, and learn the habits that stop it.**

**Task : 1 Introduction**

**The Story**

It's "Blackout" week in Wareville. The GET Bandits, Echo and Techo, have cut the town's power, and McSkidy is working by the glow of a backup generator, picking through the tools the Bandits left behind.

On one recovered machine, she finds something small and unremarkable: a tiny program that had been sitting quietly in the background, doing nothing you could see or hear. But it wasn't doing nothing. It had been lifting the saved passwords out of people's web browsers, one machine at a time, all across town. That is how the Bandits managed to stroll into every computer in Wareville as if they owned it.

That little program is a piece of malware, and today you're going to help McSkidy understand exactly what it is and how the town can shut it down. Don't worry: there's no complicated code to pull apart here. This is about awareness. By the end, you'll know what this kind of thing does, why it works, and the handful of simple habits that stop it cold.

**Learning Objectives**

Understand what malware is, and the myths that let it succeed
Recognize the main types of malware and how they differ
See how an info stealer lifts the passwords saved in your web browser
Learn the everyday habits that stop it: a password manager, MFA, and careful downloads
Watch a safe stand-in info stealer at work, and see a password manager shut it down


**Task : 2 What Is Malware**

"Malware" is just a short way of saying **malicious software**, a program written to do something harmful to you, your computer, or your information, usually without you realizing it's there.

That's the whole idea. It's software, like any other program on your computer. The only difference is that it was built to work against you rather than for you. It doesn't need to be loud or dramatic. In fact, the best malware is the kind you never notice, like the little program McSkidy found.

**A Few Myths Worth Clearing Up**

Before we go further, let's knock down some common ideas that simply aren't true. Believing these is exactly what lets malware do its job.

=> **"I'd know if my computer was infected.**" Usually not. The most successful malware is designed to stay hidden and keep your computer working normally, so you have no reason to suspect anything.
=> **"It only happens if you visit dodgy websites.**" Ordinary, trustworthy-looking downloads, email attachments, and even ads on normal websites can carry it.
=> **"Antivirus means I'm completely safe**." Antivirus is genuinely helpful and worth having, but it's a safety net, not a force field. New malware is created faster than any single tool can catch all of it. Your habits matter just as much.
=> **"It's only a problem for big companies.**" Everyday people are targeted constantly, precisely because their passwords, bank logins, and accounts are valuable and often less protected.

**The Main Types of Malware**

Malware isn't one single thing, it's a family. Here are the members you're most likely to hear about, in plain English, each with an everyday comparison to make it stick.

**Type	                    In plain English	                                               Everyday analogy
Virus	                    Hides inside a file or program and spreads when you run it	     A cold that spreads when people share things
Worm	                    Spreads by itself across a network, no clicking needed	         A weed that spreads on its own
Trojan	                  Pretends to be something safe so you'll open it	                 A gift box with something nasty inside
Ransomware	              Locks your files and demands payment to unlock them	             A burglar who changes your locks and charges you for the key
Spyware / info stealer   	Quietly watches and steals your data	                           A pickpocket going through your pockets unnoticed
Adware	                  Buries you in ads and tracks what you do	                       Junk mail that never stops**

The program McSkidy found is that fifth one, the pickpocket. It's called an **info stealer** (short for information stealer), and because it's the one causing Wareville's misery, it's the one we'll follow for the rest of this room.

**Answer the questions below**

1. What two words is "malware" short for?

Ans : Malicious Software

2. Which type of malware pretends to be something safe so that you'll open it?

Ans : Trojan

3. Which type of malware quietly watches and steals your data? (One word)

Ans : Spyware


**Task : 3 There's No Such Thing as Free Software**

McSkidy now knows what she's dealing with: an info stealer, the digital pickpocket. The next question is the one that matters most for the rest of Wareville: **how did it get onto everyone's machines, and how do we make sure it can't hurt us again?**

**How a Pickpocket Gets Into Your Pocket**

An info stealer can't do anything until someone runs it. So its whole job is to trick you into running it. The most common tricks are surprisingly ordinary:

=> **"Free" versions of software that normally costs money.** A cracked game, a "free" copy of an expensive program, an activation tool that "unlocks" paid features. These are among the most common ways info stealers spread.
=> **Fake downloads.** A site that looks like the real thing and offers you the installer you were searching for, except the installer has a passenger.
=> **Ads and search results that aren't what they claim.** Attackers pay to show fake download links right at the top of search results.
=> **Email attachments and links.** The old classic: an attachment that "needs" you to open it.

Here's the mindset to take away, and it's worth saying plainly: **if something valuable is being handed to you for free, stop and ask why**. Making good software costs real money. When the price tag disappears, the cost usually hasn't. It's just been moved somewhere you can't see. Very often, you and your data are the payment. There's no such thing as free software; there's only software where you haven't spotted the price yet.

**Why Your Browser's Saved Passwords Are a Jackpot**

When you tell your web browser "yes, remember this password," it saves that password on your computer so it can fill it in for you next time. That's genuinely convenient. It's also exactly what the info stealer came for.

You might think: surely the browser locks those away? It does, sort of. The saved passwords are kept in a scrambled (encrypted) form so a stranger can't just read the file. There's a problem, though: **the key that unscrambles them is sitting on the same computer,** because your browser needs it to fill your passwords in for you.

So when a program runs as you, on your computer, it can simply ask for that key the same way your browser does, and unscramble every saved password in a fraction of a second. No cracking, no guessing. To the computer, the info stealer looks just like you asking to see your own passwords.



That's why the Bandits walked into every machine in Wareville: everyone had let their browser remember everything.

**The Habits That Shut It Down**

The good news is that you don't need to be technical to defeat this. You need three habits.

1. **Use a password manager instead of your browser.** A password manager is a separate app whose only job is to store your passwords in a proper locked vault.
 The vault stays locked behind one strong **master password** that you type and that isn't just sitting unlocked on the machine.
 If a stealer grabs the vault file, it gets a locked box with no key, very different from the browser's "here you go" behavior.
 As a bonus, a good password manager also creates long, unique passwords for every site, so one leak can't unlock everything else. Once your passwords are in the manager, clear the ones already saved in your browser, so there's nothing left there for a stealer to grab.

One honest caveat, the same as with MFA below: a password manager isn't magic. Malware already running as you can sometimes catch the master password as you type it. But it defeats the quick, silent file-grab that emptied every browser in Wareville, which is exactly the attack we're worried about here.

2. **Turn on the second step (MFA / two-step verification). MFA (multi-factor authentication,** also called two-step verification) means that even someone who has your password still needs a second thing to log in: a code from an app, a tap on your phone, a physical key. It's a second lock on the door. It's one of the single most effective habits you can adopt, and it takes a few minutes to switch on.

A note of honesty for the curious: clever stealers sometimes grab your logged-in "session" too, which can occasionally bypass the second step. That's not a reason to skip MFA, which is still a huge improvement. It's a reason to combine all three habits rather than relying on any one alone.

3. **Be careful what you download.** Get software from the maker's own website or an official app store. Skip the "free" cracked versions entirely; that's the front door for info stealers. If a download appeared in an ad, a random link, or an unexpected email, treat it as guilty until proven innocent.

Do those three things and the pickpocket comes up almost empty-handed. That's the message McSkidy wants every resident of Wareville to hear.

**Answer the questions below**

1. According to this task, what should you use instead of your browser to store your passwords? (Two words)

Ans : Password Manager

2. What is the name of the security habit, often called "two-step verification," that requires a second thing besides your password to log in? (Two words, or its three-letter abbreviation)

Ans : Multi-Factor Authentication

3. The info stealer can read your scrambled browser passwords because the key that unlocks them is kept on the same [ ? ] as the passwords. (One word)

Ans : Computer

4. Is a cracked copy of expensive software a safe way to save money? (Yea/Nay)

Ans : Nay


**Task : 4 Catch it in the Act**

Reading about a pickpocket is one thing. Watching one work is another. You'll now run a safe **stand-in** for the Bandits' info stealer inside a locked-down practice machine, so you can see with your own eyes exactly what it took from Wareville, and then see the defense that stopped it.

Nothing here touches a real browser or a real account. The machine is pre-loaded with made-up logins belonging to fictional Wareville residents, and the tool only reads that practice data. It's a museum exhibit behind glass, not a loaded weapon.

The practice machine you started in Task 1 is ready. Open a terminal on its desktop, then move into the folder where McSkidy has quarantined the recovered tool:


**cd ~/recovered-tool**

Have a look at what's there:

**ls**

You'll see the tool, **peek-passwords.sh**, alongside its helper **peek-passwords.py**. You only need to run the first one. This is our safe stand-in for the info stealer. Do exactly what the real one did, read the browser's saved passwords, and watch what comes out:


**./peek-passwords.sh**

Look at the output. In a couple of seconds, the tool has pulled every login the residents saved in their browsers and printed the usernames and passwords in plain text. No locked vault, no master password, nothing standing in its way. This is the whole attack. It really is this quick and this quiet.

Read through the stolen logins carefully. One of the residents' entries contains this room's **flag** in place of a password. That flag is your proof that you saw exactly what the Bandits saw.

Now see the defense in action. One resident, Van Freezy, took McSkidy's advice and kept her bank login in a password manager instead of her browser. Try to open her vault the way the stealer would:


**./peek-passwords.sh --target vault**

This time the tool comes up empty: the vault is locked behind a master password that lives only in Van Freezy's head, not on the machine. The pickpocket reaches into the pocket and finds nothing worth taking. That single habit is the difference between "everything I own" and "nothing at all."

**What You Just Learned**

You've now seen, first-hand, why McSkidy was so worried, and why the fix is so reachable:

Malware is simply software built to work against you, and the sneakiest kind is the sort you never notice.
An info stealer quietly lifts your data, especially the passwords saved in your browser, which it can unscramble in seconds because the key is right there on the machine.
It usually arrives disguised as something you wanted, often "free" software, so be careful what you download.
The residents who used a password manager, switched on MFA, and downloaded carefully were the ones the Bandits couldn't rob.
Thanks to you, Wareville knows how the lights went out, and how to make sure the Bandits leave empty-handed next time.

**Answer the questions below**

1. What is the flag hidden among the stolen logins?

Ans : THM{y0ur_br0ws3r_sp1lls_secr3ts}

2. When you pointed the tool at the password manager vault, what did it manage to steal? (One word)

Ans : Nothing



