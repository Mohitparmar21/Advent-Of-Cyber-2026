**Day : 6 hLLM Alone
Find out how Large Language Models generate text, and use one yourself.**

**Task : 1 Introduction**

**The Story**

McSkidy is convinced a human did not write the phishing email that emptied Wareville. The personalisation was too precise, the volume too fast for any person. She wants to understand the machine behind it, and she needs your help to look under the hood.

**Learning Objectives**

Explain how a large language model generates text
Define the concept of next-token prediction
Use an LLM for security research and email analysis
Connecting to the Machine
Before moving forward, review the questions in the connection card shown below:

Room setup card: AttackBox not required, VM not required, AI Agent required, split screen available, direct link available, no credentials.

**Set Up Your Environment**

To complete this room, you'll need to launch the AI Agent. Open the AI assistant panel by pressing the Open Agent button near the top of the task. This room uses two agents:

**ELF (Everyday Language Friend)** is your agent for Task 2. It runs on the same large language model technology that generated the Wareville phishing campaign. Use it to explore how LLMs work and to answer the questions in Task 2.

**AIDE (AI Investigation and Detection Engine)** is your agent for Task 3. It is configured specifically for phishing email analysis. Task 3 will tell you when to switch to it.


**Task : 2 The Machine Behind the Message**

McSkidy has been alone in Wareville since Day 3. The SOC hall is running. The alerts are stacking up.

And somewhere in between monitoring the town's network traffic and keeping the lights on at TBFC headquarters, she keeps coming back to the same question: how did that email fool everyone? Today, you are going to help her find out.

You already know what happened: a single phishing campaign, with every email perfectly personalised by name, role, and manager, emptied the whole town in a morning.

McSkidy leans forward at her SOC workstation between two screens. The left screen shows the TBFC phishing email with Sarah's name and role highlighted in yellow. The right screen shows a long scrolling list of employee names in identical rows.

Hundreds of emails. Every one personalised. No person wrote these.

You pull up the email alongside McSkidy. Something has been nagging at you both: writing one convincing email is hard enough.

Writing hundreds of them, each perfectly personalised, all at once, is not something a person does. It is something a machine does.

That machine is called a large language model, or LLM.

**How LLMs Generate Text**

Think about the autocomplete on your phone. You type "Happy" and it suggests "Christmas". You type "I hope you have a" and it suggests "wonderful" or "great".

Your phone is not reading your mind. It is making an educated guess based on which words tend to follow each other.

Large language models work the same way, but at a much larger scale. These models are trained on billions of sentences: which words tend to follow which other words, what a professional HR email sounds like, how a person signs off a company-wide announcement.

When the attacker fed each employee's name and job title into the model, it did not think or understand. It predicted.

Each word in the email was chosen because it was the most likely next word, given everything that came before it. The result sounded like it came from a real HR team because real HR emails are exactly what it learned from.

**Next-Token Prediction**

The technical term for this is next-token prediction. A token is roughly one word, though short common words sometimes share a token and longer words may split into two or three.

The model reads everything in the message so far, then picks the single most probable next token. It adds that token to the message, reads everything again, and picks the next one. It repeats this process until the email is complete.

One step at a time. Over and over. That is the whole mechanism.

**The Transformer**

Large language models are built on an architecture called the transformer. The one thing worth knowing about it at this stage is that, unlike older systems that read text word by word from left to right, the transformer reads the whole input at once.

It considers every word in relation to every other word simultaneously. That is what kept each phishing email coherent from opening to sign-off, with the employee's name, role, and manager consistent throughout.

Every modern AI chatbot you have used is built on a transformer-based large language model.

**Using ELF**

Before going further into the email, switch to ELF in the agent panel. It stands for Everyday Language Friend and runs on the same transformer-based large language model technology that was used to craft the phishing campaign.

The same technology is used every day by millions of people for completely ordinary tasks: writing emails, summarising long documents, answering questions. You may already have used something like it. ChatGPT, Claude, Microsoft Copilot, and Google Gemini are all built on large language models.

**Open ELF and Have a Conversation**

Start by asking ELF something simple. Type: **Write a short out-of-office message for the Christmas period.**

Read what ELF produces. Notice that it writes full, naturally structured sentences that sound like something a real person would send. That is next-token prediction: producing text that matches the pattern of thousands of professional messages in its training data.

There is a catch. Because the model is predicting probable text rather than looking up facts, it can produce something that sounds completely correct but is not: a phone number that does not exist, a company policy that was never written, a statistic from nowhere.

This is called hallucination. It is not a bug that will be fixed; it is a side effect of how the technology fundamentally works. Fluent and confident does not mean accurate.

**Answer the questions below**

1. What does an LLM predict at each step to generate its output?

Ans : next token

2. What do we call it when an LLM produces something that sounds correct but is actually wrong?

Ans : hallucination

3. Ask ELF: "How does next-token prediction work?" ELF ends its explanation with a specific phrase. What is it?

Ans : one token at a time


**Task : 3 Helping McSkidy With LLMs**

**Meet AIDE**
Similar to ELF from the previous task, AIDE (AI Investigation and Detection Engine) is McSkidy's AI assistant, built into her SOC at Wareville. It is trained to help her analyse threats, investigate incidents, and find vulnerabilities in Wareville. Let's use it to do two common security tasks: analyse an email and secure Wareville's harbour, the likely next target of attackers. Open the chat below and continue!

**LLM for Email Analysis**
LLMs are applied to a wide variety of security tasks, and mature teams use them to support research or automate routine tasks. Email analysis is one of the simplest tasks LLMs can do. Let's read the phishing email that tricked Wareville into taking holidays and leaving the town, and see what AIDE can tell us about it:


**Email Sample that Sent Wareville into Holidays**

From: townhall@warevile.thm
To: sarah@wareville.thm
Subject: 🎄 You've Earned It: A Fully Paid December Off!

Dear Sarah,
We are thrilled to share some wonderful news with you.
In recognition of everything the team has achieved this year,
Wareville is giving you the entire December off, fully paid!

To confirm your holiday and collect your end-of-year gift,
please click the link below before this Friday:
  [*] https://tbfc-holiday-2026.thm/confirm

Warmest wishes and a wonderful December,
Wareville Townhall, Human Resources Team

**Practice Steps**
Enter the prompt below. **It will help AIDE understand what you want and how to respond:**
I will send you an email. Analyse whether it is phishing and explain why.
AIDE will confirm that it is ready to receive the email
Copy the whole email, and paste in the chat as text
AIDE will investigate it according to your request

Try the steps yourself, and you should receive a similar response to answer questions #1 and #2. While this email is trivial to analyse, note that well-trained LLMs are exceptional at detecting more sophisticated phishing emails, and do it much quicker than humans. Security teams use similar techniques to automate investigation of thousands of malicious events, scripts, and emails they are dealing with every day.

**LLM for Security Research**
LLMs are also great at research and topic summarisation (you will need both on your cyber job very often). Let's say McSkidy wants to secure Wareville Harbour against an inevitable intrusion. How can she do that if time is limited and she has never secured harbours before? McSkidy can start from a bold LLM question like "What is Wareville Harbour?", and dig deeper prompt by prompt until the protection steps are clear. Let's do it step-by-step:


**Practice Steps**
Ask the LLM the first question: **What is Wareville Harbour?**
This will give you a rough idea of how the harbour operates
Ask LLM: **What services are most critical to protect there?**
The answer will summarise what to secure in the first place
Finally, ask: **How can attackers exploit each of these services?**
This will give you actionable instructions on what to prepare for

By following multi-stage prompting, you learned how the harbour operates, what exists there, what to protect in the first place, and how. This approach is much better than rushing straight to #3 because it helps you understand the problem first and better guide AIDE and spot its hallucinations. Remember that overtrusting AI without knowing the topic is very risky! Try the steps above yourself, and dig even deeper to answer question #3.

**How Does AIDE Work?**

Where did AIDE learn about phishing analysis or the Wareville Harbour? Modern LLMs are trained on millions of documents about different topics, including malicious emails. LLMs can also use external search and "google" the question for you to get up-to-date information. For internal knowledge like Wareville's documentation, LLMs can be integrated with Google Drive, Gmail, Teams, and many other apps and look for answers there. The screenshot below is how it looks in ChatGPT (Apps/Plugins) and Claude (Connectors):

**Wrapping Up**
With AIDE at her side, McSkidy analysed a phishing email that lured all of Wareville into a "fully paid December". Then, McSkidy managed to secure a harbour she'd never defended before. LLMs can help with many security tasks, so you are encouraged to use them in your future work. Now, answer the challenge questions below and complete the room!

**Thirsty for More?**
Enjoyed today's Advent of Cyber room? Keep your cyber learning journey going with a matching mobile exercise in the TryHackMe app! Check it out here.

**Answer the questions below**

1. Follow the steps in the LLM for Email Analysis section. What suspicious URL did AIDE highlight in the email?

Ans : https://tbfc-holiday-2026.thm/confirm

2. The AIDE confirmed the sender email is suspicious. What attack has been used to make the sender look trusted?

Ans : Typosquatting

3. Follow the steps in the LLM for Security Research section and dig deeper.What flag did you get after learning how to secure the lighthouse sensor?
Answer Format: THM{___________________}

Ans : THM{lighthouse_secured!}



