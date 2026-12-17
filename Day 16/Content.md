<img width="1907" height="467" alt="da16" src="https://github.com/user-attachments/assets/47770754-40ff-47f2-bdab-20cf20037161" />

**Day 16 : Footprints in the Snow**
**Help McSkidy trace an SSH brute-force attack through Linux authentication logs.**

**Task : 1 Introduction**

The Story

<img width="2880" height="450" alt="Story16" src="https://github.com/user-attachments/assets/79787c8c-7071-462c-8f95-b79ae7ba00bf" />

The town of Wareville is under attack again. The GET Bandits have found a forgotten server connected to the town's network, and they are trying to break into it. McSkidy's SOC team detected hundreds of failed login attempts coming from an unknown machine, but before they could block the attacker, the system was compromised.

Inside the server is valuable information about the attackers' next move. The only way to uncover whether the threat actor successfully logged into the environment is to investigate the login attempts, understand how attackers break into systems, and recover the credentials they used.

Your mission is to help McSkidy investigate the compromised server, understand how brute-force attacks work, and learn how defenders detect and prevent them.

**Learning Objectives**

Understand what SSH is and how remote authentication works
Learn how attackers perform password brute-force attacks against SSH services
Recognise brute-force activity inside authentication logs
Understand how to defend SSH servers against password attacks

Credentials : 

Username = analyst
 
Password = Analyst123!
 
IP address  =  MACHINE_IP
 
Connection via  = SSH


**Task : 2  Starting from The Basics**

Before investigating the attack, we first need to understand the service the attackers targeted. The server McSkidy discovered was not accessed directly. Instead, the GET Bandits attempted to connect remotely using SSH.

SSH is a protocol that allows users to securely connect to another computer over a network. System administrators use SSH every day to manage servers, update software, transfer files, and troubleshoot machines without physically being in front of them.

When someone connects through SSH, the server asks for proof of identity. This process is called authentication. The user provides credentials, usually a username and password, and the SSH server checks whether they are correct. If the credentials match, access is granted. If they do not, the login attempt is rejected.

**How SSH Authentication Works**

Imagine a locked door protecting a server. The username is the name written on the keycard, and the password is the secret code needed to open the lock. SSH checks both pieces of information before allowing entry.

The authentication process looks like this:

Step	Description
1. Connection	A user connects to the SSH service running on a server.
2. Username	The user provides the account name they want to access.
3. Password	The user provides a password to prove they own the account.
4. Verification	The SSH server checks whether the credentials are correct.
5. Access	A successful login creates a remote shell session.
On Linux systems, the most common way to connect to an SSH server is with the ssh command. The basic format is:

Connecting to an SSH Server Using a Password : 

**user@tryhackme:~$ ssh username@server_ip
username@server_ip password:
Welcome to Ubuntu Server
username@server:~$**

The command tells the SSH client which account to use and which server to contact. The server then asks for the password before deciding whether to allow access.

**Password Authentication vs Key Authentication**

SSH can use different methods to verify users. The two most common are password authentication and SSH key authentication.

Password authentication relies on a secret phrase that the user remembers. This is convenient, but it creates a problem: passwords can be guessed. Weak, reused, or common passwords give attackers a chance to break into accounts through repeated attempts.

SSH key authentication works differently. Instead of typing a password, the user proves their identity using a pair of cryptographic keys: a private key kept secret by the user and a public key stored on the server. Because the private key cannot realistically be guessed, this method is much harder to attack.

When using SSH keys, the login process changes slightly. The SSH client uses the private key stored on the user's machine, and the server checks whether it has the matching public key configured for that account. If the key pair is valid, access is granted without asking for a password.

Connecting Using an SSH Key : 

**user@tryhackme:~$ ssh -i id_rsa.pem username@server_ip
Welcome to Ubuntu Server
username@server:~$**

The -i option tells the SSH client which private key file to use. In this example, id_rsa.pem is the private key that proves the user's identity. If the server has the matching public key configured, the user is logged in successfully.

The main difference is that password authentication requires the user to prove they know a secret, while key authentication requires the user to prove they possess the correct private key.

Authentication      Method	Strength	                Weakness
Password        	Simple and easy to deploy	        Can be guessed through brute-force attacks
SSH Keys	S       trong cryptographic protection	  Requires careful key management

**Why Attackers Target SSH**

SSH is valuable to attackers because a successful login gives them a real account on the system. Unlike some attacks that only exploit a single application, an SSH compromise can provide a remote command line where attackers can explore files, steal information, install tools, and move deeper into a network.

**Connect to the Compromised Host**

You have learned how SSH works from the previous task, so now let's connect to the compromised server. We will connect to the same VM that you started in Task 1. To do this, we will run the following command:

Connecting to Compromised Host : 

**user@tryhackme:~$ ssh analyst@MACHINE_IP
analyst@MACHINE_IP password: # Using Analyst123! password**

**Answer the questions below**

1. What UID number do you see after running the id command on the compromised host?

Ans : 1002


**Task : 3  Threat Actor's Side**

McSkidy now understands what the GET Bandits targeted, but one question remains: how did they get past the login screen? The attackers did not exploit a flaw in the server itself. Instead, they relied on a much simpler idea: keep trying passwords until one works.

This technique is called a brute-force attack. It is a method where an attacker attempts many possible passwords or keys until they discover the correct one. The attacker does not need to know the password beforehand; they simply rely on repeated guesses and automation to increase their chances of success.

Although the idea is simple, it can become extremely effective when users choose weak passwords. A password such as password123 or welcome1 may only take seconds to discover with automated tools.

**How SSH Brute-Force Attacks Work**

During an SSH brute-force attack, the attacker needs three main pieces of information:

**=> The target server:** The IP address or hostname running the SSH service
**=> The username:** The account they want to access
**=> A list of possible passwords:** A collection of common or stolen passwords to test

The attack follows a simple process:

Step	Description
1. Find SSH	The attacker discovers a server with SSH exposed.
2. Choose a username	The attacker identifies a possible account to target.
3. Try passwords	Automated tools test many password combinations.
4. Find a match	A successful password provides access to the account.

**Manual Password Guessing**

An attacker could attempt logins manually using the ssh command. However, this method is slow and unrealistic when hundreds or thousands of passwords need to be tested.

**A Manual SSH Login Attempt :**

**attacker@machine:~$ ssh admin@10.10.10.10
admin@10.10.10.10's password:**

**Permission denied, please try again.**

Repeating this process by hand would take far too long. This is why attackers use automated tools that can send many login attempts without manually typing every password.

**Automating the Attack with Hydra**

One of the most common tools used for password brute-force testing is hydra. Hydra is a fast login cracker that supports many network services, including SSH, FTP, HTTP, and more.

Security professionals also use tools like Hydra during authorised penetration tests to identify weak passwords before attackers find them.

The basic syntax for testing SSH credentials with Hydra is:

Hydra SSH Syntax : 

**hydra -l username -P passwords.txt ssh://server_ip**

Each option has a specific purpose:

Option	Meaning
-l	Specifies the username to test
-P	Provides a file containing password guesses
ssh://	The service being tested
server_ip	The target machine address

**Walking Through an Example**

Imagine an attacker has discovered an SSH server and believes the username is it-backup. They also have a small password list containing common passwords.

Running a Hydra SSH Attack : 

**attacker@machine:~$ hydra -l it-backup -P wordlist.txt ssh://10.81.116.39
Hydra v9.5 (c) 2023 by van Hauser/THC & David Maciejak - Please do not use in military or secret service organizations, or for illegal purposes (this is non-binding, these *** ignore laws and ethics anyway).
Hydra (https://github.com/vanhauser-thc/thc-hydra) starting at 2026-07-27 12:22:00
[DATA] max 16 tasks per 1 server, overall 16 tasks, 99 login tries (l:1/p:99), ~7 tries per task
[DATA] attacking ssh://10.81.116.39:22/
[22][ssh] host: 10.81.116.39   login: it-backup   password: Password321!
1 of 1 target successfully completed, 1 valid password found**

The important line is the one reporting a valid login:

**login: it-backup   password: Password321!**

The attacker now has working credentials and can use them to connect through SSH. This is why weak passwords are dangerous: the SSH service itself was secure, but the password protecting the account was easy to guess.

**Why Brute-Force Attacks Succeed**

A brute-force attack does not rely on breaking encryption or bypassing SSH security. It succeeds when the account protection is weak enough for repeated guesses to eventually reveal the correct password.

The success of this attack depends on several factors:

**Password strength:** Short and common passwords are much easier to guess
**Password reuse:** A leaked password from another service may also work on SSH
**Available information:** Knowing usernames or organisation details helps attackers narrow their guesses
**Automation:** Tools like Hydra can perform thousands of login attempts much faster than a human

**Answer the questions below**

1. Which tool do attackers regularly use for brute-force attacks?

Ans : hydra


**Task : 4 Ready to Detect**

The GET Bandits may have tried to hide their activity, but every action they performed left traces behind. When someone attempts to connect to a Linux server through SSH, the system records important details about the login attempt.

These records are called authentication logs. They contain information about successful logins, failed password attempts, invalid usernames, and other events related to user authentication.

For defenders, these logs are like a security camera. They do not stop an attacker, but they provide evidence of what happened and can reveal suspicious behaviour.

**Understanding SSH Authentication Logs**

On many Linux systems, SSH authentication events are stored in the /var/log/auth.log file. Administrators and security analysts regularly review this file when investigating suspicious login activity.

Viewing SSH Authentication Logs : 

**user@server:~$ cat /var/log/auth.log
2026-07-27T10:22:04 corp-srv sshd[2190]: Failed password for it-backup from 10.10.130.54 port 59811 ssh2
2026-07-27T10:22:04 corp-srv sshd[2198]: Failed password for it-backup from 10.10.130.54 port 59809 ssh2
2026-07-27T10:22:05 corp-srv sshd[2330]: Failed password for invalid user it-admin from 10.10.130.54 port 59854 ssh2
2026-07-27T10:22:06 corp-srv sshd[2190]: Accepted password for it-backup from 10.10.130.54 port 59811 ssh2**

Each line provides information about what happened during the login attempt. The most important parts are:

Log Entry	Meaning 
Failed password	A login attempt was made, but the password was incorrect.
invalid user	The username does not exist on the system.
Accepted password	A successful password login occurred.

**Spotting Brute-Force Behaviour**

A single failed login is not unusual. Users forget passwords, mistype usernames, or accidentally enter incorrect credentials. The warning sign is when hundreds of failed attempts appear close together.

During a brute-force attack, defenders usually notice patterns such as:

The same IP address making many login attempts
Repeated attempts against the same username
Attempts against many different usernames
A successful login after many failures

For example, these entries show a clear attack pattern:

Identifying Suspicious Login Activity :

**Failed password for admin from 10.10.10.50 port 42100 ssh2
Failed password for admin from 10.10.10.50 port 42101 ssh2
Failed password for admin from 10.10.10.50 port 42102 ssh2
Failed password for backup from 10.10.10.50 port 42103 ssh2
Accepted password for backup from 10.10.10.50 port 42104 ssh2**

The important clue is the repeated attempts coming from the same source. The final successful login suggests the attacker eventually discovered valid credentials.

**Filtering Logs Efficiently**

Real authentication logs can contain thousands of lines. Instead of reading everything manually, investigators use command-line tools to search for useful information.

The grep command searches through text and displays only lines matching a specific keyword. For example, we can search for failed SSH attempts:

Searching for Failed Logins :

**user@server:~$ grep "Failed password" /var/log/auth.log
Failed password for invalid user admin from 10.10.10.50 port 43210 ssh2
Failed password for invalid user admin from 10.10.10.50 port 43211 ssh2**

We can also search for successful logins:

Searching for Successful Logins:

**user@server:~$ grep "Accepted password" /var/log/auth.log
Accepted password for backup from 10.10.10.50 port 43215 ssh2**

Combining failed and successful login information helps investigators understand the complete story: who tried to access the system, how many attempts were made, and whether the attacker eventually succeeded. It is important to understand that this type of investigation is effective when password-based authentication is used. It may not provide the same visibility in cases where authentication is performed using keys instead of passwords.

**Now Help McSkidy**

McSkidy now has access to the compromised server logs. She needs to determine exactly what happened: where the attack came from, which account was targeted, and whether the GET Bandits successfully logged in.

Open the authentication logs and investigate the SSH activity in the /var/log/auth.log.1 file. Look for repeated failed attempts, identify suspicious IP addresses, and find the successful login that reveals whether the attackers reached the system.

Thirsty for More?

Enjoyed today's Advent of Cyber room? Keep your cyber learning journey going with a matching mobile exercise in the TryHackMe app! Check it out here.

**Answer the questions below**

1. Was the server actually under a brute-force attack? (Answer Format: Yea/Nay)

Ans : Yea

2. Which IP address was used for the brute-force attack?

Ans : 192.168.130.54

3. Which users were targeted by the brute-force attack? List them in alphabetical order.

Ans : it-admin, it-backup, it-support

4. Which of the user accounts actually exists on the system?

Ans : it-support

5. When was the active user's password first cracked during the brute-force attack? (Answer Format: YYYY-MM-DD HH:MM:SS)

Ans : 2026-07-28 10:27:29






