
**Day 9 : Next Door Neighbour
Change one number in a web address and read somebody else's private data. Your first proper break-in, and it is easier than you think.**

**Task : 1 The portal has been busy**

**DAy 9 The Story**

McSkidy knows who she's dealing with now. The web focus, the way they work through a site endpoint by endpoint, the sheer cheek of it. The GET Bandits.

Which means the next question is how much damage they have already done, and the Gazette's subscriber portal is where she is most worried. Thousands of Wareville residents have accounts on it, with their names, addresses and payment details sitting inside. She still has her own subscriber login, so rather than wait to find out what the bandits managed, she is going to log in as herself and try the first thing they would have tried.

**Learning Objectives**

Understand what an IDOR is and why it happens
Spot a number in a web address that you are allowed to change
Read another user's private data by changing it
Understand why hiding the number does not fix anything


**Task : 2 one Number Away**

**The Coat Check**

Picture the coat check at a hotel. You hand over your coat, the attendant gives you ticket number 42, and your coat goes on hook 42. When you come back, you hand over the ticket and the attendant fetches whatever is on hook 42.

Now picture an attendant who never actually looks at your face. You walk up, say "forty-three please", and they hand you somebody else's coat without a second thought. You did not pick a lock or sneak past anyone. You asked politely for a thing that was not yours, and nobody checked.

Websites do this constantly.

**Theory:** **IDOR** stands for Insecure Direct Object Reference, which is a mouthful for a very simple idea. Websites keep your data in numbered slots, and they often put that number straight into the web address so the site knows which one to fetch. That number is the coat check ticket. It becomes an IDOR when the site fetches whatever number you ask for without ever checking whether it is yours. The number is sitting in the address bar, and you are allowed to type anything you like in there.

"Let's see if they've got an attendant who looks up," McSkidy says.

**Your Own Account First**

Sign in to the portal with McSkidy's subscriber details:

**Username = mcskidy
Pass = h0meAl0ne2026**

You will land on her account page. It shows her name, her subscription, her address, and the notes the Gazette keeps on her account. All perfectly normal, and all information she is entitled to see.

It ends with something like this:

http://MACHINE_IP/account.php?user_id=54

Theory: A web address carries instructions as well as a location. Everything before the **?** says which page you want; everything after it tells that page what to show. Each instruction is a name and a value joined by **=**, and that pairing is called a parameter. Here the name is **user_id** and the value is **54,** which is McSkidy's slot number. The page is not showing her account because she signed in as herself; it is showing her account because the address says **54**.

"Fifty-four," she says. "And nothing stopping me typing anything else."

Now look at the web address at the top of the browser. Not the page, the address bar itself.

**Changing One Number**

Click into the address bar, change 54 to a different number, and press enter.

Somebody else's account page loads. Their name, their address, their private account notes, all of it, sitting there for you to read.

That is it. That is the break-in. No tools, no clever payload, nothing that would look unusual in a log. You asked for a different number and the site gave it to you.

"Oh, that's bad," McSkidy says quietly. "That's really bad."

**How Far Does It Go**

Try a few more numbers and you will notice the accounts change with them. Every subscriber the Gazette has is sitting behind one of these numbers, and there is nothing to stop you working through them one at a time.

Try the low numbers. Accounts get created in order, so the smallest numbers are the oldest accounts, which usually means the people who set the whole thing up in the first place.

Work your way down to **user_id=1**. That account belongs to the Gazette's own head of security, and their account notes contain a flag, along with something they wrote about what has been happening in Wareville that the bandits would rather nobody read.


**Theory:** Trying every number in turn like this is called enumeration. A person can do it by hand for a few accounts, but an attacker would write a short script to request every number from 1 upwards and save whatever comes back. A site with fifty thousand subscribers can be emptied in a couple of minutes this way, which is exactly how real-world breaches of millions of customer records have happened.

**So Why Did That Work**

Here is the question worth stopping on. McSkidy logged in properly, with her own real password. So why did the site let her read someone else's account?


Notice that the missing check is there in both requests, not just the second one. When you asked for account 54, the site handed it over without confirming it was yours. It just happened to be yours. The flaw was there the whole time and nothing gave it away until you asked for something you should not have.


**Theory:** Two different checks need to happen when you ask a website for something, and they answer two different questions. Authentication asks "who are you?" and you answer it by logging in. Authorisation asks "are you allowed to have this specific thing?" and the site has to answer that one itself, every single time.

The Gazette portal does the first check and skips the second. It confirms you are logged in as somebody, then trusts the number in the address bar to decide what to show you. Being logged in as a user gets treated as permission to see any user.

"They checked my ticket," McSkidy says. "They never checked my face."

**Answer the questions below**

1. What is the name of the parameter in the address bar that decides which account is displayed?

Ans : user_id

2. What flag is stored in the head of security's account notes?

Ans : THM{n3v3r_ch3ck3d_th3_t1ck3t}

**Task : 3 Hiding the Number Is Not a Fix**

When a developer finds out their site has an **IDOR**, the tempting fix is to make the number harder to read. It does not work, and it is worth knowing why.

The first attempt is usually to disguise it. Instead of **user_id=54**, the site sends **user_id=NTQ=**, which certainly looks like it means something.


Theory: **NTQ= is** just the number 54 written in **Base64**, which is a way of rewriting data using a limited set of characters. It is a disguise, not a lock. Anything written in Base64 can be turned straight back with no password and no effort, either with the **base64 -d** command or by pasting it into the free web tool CyberChef.

So the attacker decodes it, gets 54, adds one, encodes 55, and carries on exactly as before. All the disguise bought was about ten seconds.

The second attempt is better. Instead of counting 1, 2, 3, the site gives every account a long random identifier, so there is no next number to guess. This genuinely helps, and it is worth doing. However, it is still not a fix. If an attacker gets hold of a valid identifier some other way, from a shared link or a forwarded email, the site will hand over that account just as happily as before. Guessing got harder. Asking did not.

The only thing that actually closes an IDOR is the site checking, every single time, that the account you are asking for is yours before it sends anything back. The check has to happen on the server, where you cannot touch it, because anything the browser is trusted to enforce can simply be ignored.

McSkidy writes the whole thing up, fires it over to the Gazette, and sits back to look at the flag she pulled out of the head of security's notes.

One site, one hole, and she found it before the bandits finished with it. That should feel better than it does.

"If the portal was this easy," she says, "what about everything else in this town?"


