
**Day : 23 IAM Home Alone**
**Learn basic AWS enumeration and privilege escalation to regain access to your cloud.**

**Task : 1 Introduction**

The Story

<img width="2880" height="450" alt="image" src="https://github.com/user-attachments/assets/9da708e2-1988-4a86-a760-ad6efd68da6c" />


"We finally know where he's hiding," Echo says, looking at the screen. "The Power Plant. That's his base of operations."

"Great, let's go!" McSkidy adds.

"Not so fast," says Echo, frowning at the screen. "The systems are in lockdown, and the controls are in a cloud account. It looks like Techo locked us out."

"Of course he did. But..." says McSkidy, tapping her chin. "...I think I have an old temp account somewhere. Maybe that could help."

**Learning Objectives**

Enumerate IAM users, policies, and roles from the AWS Console
Understand what IAM role assumption ("Switch Role") does and perform it
Read objects out of an S3 bucket
Use the Lambda console Test feature to run a function

**Connecting to the Machine**

Before moving forward, review the questions in the connection card shown below:

<img width="1800" height="1200" alt="image" src="https://github.com/user-attachments/assets/be10212d-46bb-4967-a7b7-c7146d10a991" />


**Info:** To start the AWS environment, click the Cloud Details button at the top of the room, then click Generate Environment. When the environment is ready, use the Credentials tab to navigate to the AWS Console and log in. Ensure you are in the us-east-1 region.

Navigate to the AWS Console login form by using the link provided in the Credentials tab and fill in the form with the credentials.


<img width="357" height="508" alt="image" src="https://github.com/user-attachments/assets/0dddc4d0-25a6-4862-8aaf-cdc163c8b73c" />


Note: It is normal to see a toast message when the AWS infrastructure is under heavy load. Please try again pressing the Generate Button in 3-5 minutes.


**Task : 2  Enumeration**

"I am logged in!" McSkidy says. "Most likely, Techo ignored it as a service account. Now what?"

"Now we go on the offense," says Echo, smiling. "Before you touch anything, look around. Let's see what we can do and what we can leverage."

<img width="1800" height="1200" alt="image" src="https://github.com/user-attachments/assets/28ba6e88-9660-4fdd-a44d-141f93617b79" />


**Looking Around**

In the AWS Console, search for IAM and open the service.


<img width="926" height="262" alt="image" src="https://github.com/user-attachments/assets/4f00e87e-ddee-4e45-aa23-bc269b2c4c36" />


Click IAM users in the left-hand menu.


<img width="587" height="349" alt="image" src="https://github.com/user-attachments/assets/85e1d446-1c3a-4b76-9ba9-f543bcdecb73" />


Theory: An IAM user is an identity in an AWS account, something a real person can sign in as. Every user can have permissions attached directly or through a group.

"Huh, that's my account, yours, and his. Our accounts have no policy attached and no group assigned. Locked out indeed," says McSkidy, pointing at the screen.

**Temporary Permissions**

"Let us start from your temp account and see what we can work with," says Echo.

In the users list, click the entry matching the provided user. Open the Permissions tab, then expand the attached lab policy. Look for the sts:AssumeRole entry and note down the role name.


<img width="857" height="693" alt="image" src="https://github.com/user-attachments/assets/864a06de-1f0a-4c80-b68e-939d6c4bc053" />


here," says Echo. "One real permission we might use: sts:AssumeRole and it is scoped to one role."

Advanced - CloudShell Commands

**Answer the questions below**

1. How many IAM users are there in total in this account?

Ans : 6


**Task : 3 Finding Away**

The policy states that I can assume some role. What actually is a role in this case?" McSkidy wonders.

"Different kind of identity," Echo says. "You do not log in directly, you become it, temporarily, if something already trusts you to."

Theory: A role is an identity with its own permissions, but no password or login of its own. Instead, its trust policy lists exactly who is allowed to "become" it: a user, another role, or an AWS service. That's the key difference from a user: a role always has to be handed to you by something that trusts you.

**Tracking Down the Role**

In the IAM Console, click Roles in the left-hand menu, and search for a role name that matches the role in the policy.


<img width="578" height="299" alt="image" src="https://github.com/user-attachments/assets/d8d0a83a-e215-4527-94c8-f329642704b9" />


Click the role. Then, in the Permissions tab, expand the attached policy.


<img width="814" height="674" alt="image" src="https://github.com/user-attachments/assets/e78bb75d-ee6b-4fb3-b99a-52dc487e682a" />


Navigate to the Trust relationships tab and look at the trusted entities. This should match your temporary user.


<img width="693" height="348" alt="image" src="https://github.com/user-attachments/assets/f2bc2a9b-6804-454b-85e5-5831c6538845" />


"There you go!" Echo says. "You have permission to read a specific bucket and the appropriate trust."

Advanced - CloudShell Commands

**Answer the questions below**

1. What is the name of the first role you found?

Ans : PowerPlantAuditRole


**Task : 4 Escalation**

"Alright," says Echo. "Time to actually become it. Or better said, time to switch roles."

Theory: Switch Role (the console version of sts:AssumeRole) temporarily swaps your active permissions for a role's, without logging out. Everything you do next happens as the role instead, until you switch back or the session expires.

**Becoming the Auditor**

Click the account menu in the top-right corner of the console, then Switch Role.

Info: If multi-session is turned on, you can first click the Turn off multi-session support button and log in again with the provided credentials.


<img width="306" height="612" alt="image" src="https://github.com/user-attachments/assets/04a2cdea-bc8b-4fe4-94da-6888f822982c" />


Fill in your own account ID and the role name you found, and confirm. Optionally, you can also customize the displayed name and color.


<img width="821" height="569" alt="image" src="https://github.com/user-attachments/assets/a1cb4f5c-4de7-43f3-923e-304e731421de" />


"You're in. Now look for anything useful with your newfound role. Remember that you have S3 permissions now, so better start from there."

Into the Vault

Search for S3 and open the service.


<img width="554" height="177" alt="image" src="https://github.com/user-attachments/assets/084c9461-8a8d-4fc5-b99c-f124d4f4497b" />


There is one bucket in the account. Click on it.


<img width="659" height="300" alt="image" src="https://github.com/user-attachments/assets/16c888c3-2d74-4439-8e75-81f057d0d4e0" />


Theory: The S3 service stores files as objects inside buckets. If a role's permissions allow it, you can open a bucket in the console the same way you'd browse a folder, and download or preview any object inside it.

Ensure you open and note down the value from password.txt as you will need it later.


<img width="1267" height="206" alt="image" src="https://github.com/user-attachments/assets/367f99a5-3a10-49ec-b5e2-92d05c8f9ae5" />


"Notes, status log, access code..." McSkidy reads them over. "And also this ops-access one: Ops role for Power Plant systems."

"That sounds interesting, let's have a look."

Open the ops-access.txt file in the bucket, and note down the role name. Navigate back to the IAM service and Roles.


<img width="578" height="299" alt="image" src="https://github.com/user-attachments/assets/49d03423-083c-4476-b5d2-5e0985fb939a" />


Look at the permissions for the second role, like you did before.


<img width="827" height="663" alt="image" src="https://github.com/user-attachments/assets/37e5e972-79fd-4d93-a056-48402beb904d" />


"Yes, this helps us move forward, you can actually run a Lambda function," adds Echo.

**Becoming Ops**

Switch role again, this time using the new role name from the S3 file.


<img width="814" height="572" alt="image" src="https://github.com/user-attachments/assets/28df0513-18ba-4be4-8a6e-10125f41dc34" />


"Ok, now what? This hopping around is confusing me," says McSkidy, shrugging.

Advanced - CloudShell Commands

**Answer the questions below**

1. What is the access code you found inside the vault?

Ans : TechoWasHere99

2. What is the name of the second role, the one found in the vault file?

Ans : PowerPlantOpsRole


**Task : 5 Unlock** 

"Ha-HA, ops role can actually do something. And we found a password to work with," exclaims Echo.

**Find the Control Function**

Search for Lambda and open the service.


<img width="611" height="256" alt="image" src="https://github.com/user-attachments/assets/01d6c2a8-169f-4230-8ffd-0e1d4f77ef94" />


Click on the PowerPlantUnlock function, then click the Test button and create a new test event.


<img width="1132" height="607" alt="image" src="https://github.com/user-attachments/assets/eb6d051a-e90a-499f-a69f-734e87a0e326" />


Theory: AWS Lambda runs a small piece of code on demand, without you managing a server. The console's Test form lets you run that code directly, feeding it whatever input you want and watching what it returns.

"Let's just try and run it, see what happens," says McSkidy.

In the test event window, insert a name for the event, clear the values between the curly brackets, click the Save button, and then click the Invoke button.


<img width="628" height="690" alt="image" src="https://github.com/user-attachments/assets/d140b6e3-8550-4969-9a6b-3c2618dbfbd4" />


**Lambda Test**

{
  "status": "ACCESS DENIED",
  "message": "Invalid or missing access code. PowerPlant systems remain locked.",
  "components": [
    "[ ] Reactor Core - LOCKED",
    "[ ] Cooling System - LOCKED",
    "[ ] Turbine Control - LOCKED",
    "[ ] Main Gate - LOCKED",
    "[ ] Security Doors - LOCKED"
  ]
}

"Try the password we just found," confirms Echo.

**Unlocking the Plant**

Change the test event to include the access code you found. The input should look like the code snippet below, replacing the redacted part. Then invoke the function again, this time with a new input.


**Lambda Input**

{
  "password": "[REDACTED]"
}
They hear a rumbling coming from the Power Plant. Something is happening.


**Lambda Output**

{
  "status": "ACCESS GRANTED",
  "components": [
    "Reactor Core - UNLOCKED",
    "Cooling System - UNLOCKED",
    "Turbine Control - UNLOCKED",
    "Main Gate - UNLOCKED",
    "Security Doors - UNLOCKED"
  ],
  "flag": "[REDACTED]"
}

"That's it. We did it," McSkidy breathes. "We have unlocked everything."

Advanced - CloudShell Commands

**Answer the questions below**

1. What is the flag returned once the Power Plant is unlocked?

Ans : THM{th3_f1n4l_sh0wd0wn}



**Task : 6 Epilogue**

"We have regained full access to the Power Plant," Echo says, already heading for the door. "Quickly, he might still be inside."


<img width="1800" height="1500" alt="image" src="https://github.com/user-attachments/assets/34d64c2e-e7a8-41c2-a33e-c1f4e1a1cf16" />


McSkidy and Echo rush to the Power Plant, and enter...

**What's Next?**

Techo got in because his access was far bigger than it needed to be. Before the final showdown, or once the dust has settled, learn how to stop that from happening with these rooms:

Security Principles - learn least privilege and the other rules that keep access under control
Cloud Security Pitfalls - discover the most common cloud mistakes and how defenders catch them
