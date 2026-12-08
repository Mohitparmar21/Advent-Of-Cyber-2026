**Day 7 Home (Page) Alone
Learn how the web works and meet new AoC characters along the way.**  


**Task : 1 Introduction** 

**The Story**

Home alone in an empty Wareville, McSkidy isn't ready to panic. Last week on Day 6, she used an LLM to investigate the email that sent Wareville away on holiday. Today, it's time to focus on the suspicious URL buried inside it. By taking it apart and learning how the website really works, we will uncover who was behind the phishing email and learn many things along the way.

**Learning Objectives**

Learn the building blocks of a web page: HTML, CSS, and JS
Explore how the World Wide Web works behind the scenes
Investigate the URL and get closer to uncovering the AoC mystery


**Task : 2 How a web page is made**

**The Bait Behind the Holidays**

The email that tricked Wareville into leaving the town for "holidays" serves the dual purpose: to leave the town undefended and McSkidy home alone, and lure the town into clicking the link, **https://tbfc-holiday-2026.thm/confirm**. The attackers already disabled access there, but McSkidy was quick enough to save the copy in the TBFC office. Let's find out how it works and what's inside!

McSkidy at her laptop studies an email promising a fully paid December off, thinking its link looks suspicious.

**What the Browser Really Sees**

Open the website on the right by clicking the View Site button above. You should see three tabs, the first tab is what email recepients saw when clicking the link, the second is the code that your browser reads and builds the page from it, and let's keep the third tab for later. Your web browser builds the page by reading HTML, CSS, and JavaScript, the three pillars of any website. Let's see how they work!


**HTML**

**HTML (HyperText Markup Language)** defines the structure of web pages: text blocks, buttons, images, and more. It does this by wrapping content in tags like **<h1>**, **<p>**, and **<img>** that label each piece of content and tell the browser what it is and how the tags work together. Below is the simplest HTML page that you can copy to your text editor, save as webpage.html, and open with your browser:


**The Simplest HTML Web Page**

<!DOCTYPE html>
<html lang="en">
<head>
  <title>AoC Website</title>
</head>
<body>
  <img src="https://tryhackme.com/img/favicon.png" width="100px">
  <h2>Welcome to Wareville!</h2>
  <p>
  This town is home to the places that keep the Christmas running:
  the town hall, harbour, power grid, TBFC office, and more.
  Don't forget to visit The Rusty Packet, our local pub!
  </p>
</body>
</html>

Note :  that the whole HTML page should be wrapped in the **<html>** tag, which contains two more tags: **<head>** for styles and JavaScript, and **<body>** for what you actually see on the page. If you want to add a paragraph, add it inside the body.


**CSS**

**CSS (Cascading Style Sheets)** defines the style of HTML elements: colors, fonts, sizes, alignment, and backgrounds. Without CSS, every website would look the same - and pretty boring. CSS syntax is different from HTML: instead of tags, you write rules. For example, the rule **h1 { color: red; }** makes all headings red. You can add CSS rules to the **<style>** tag; try it out yourself:


**The Same Page, But Now With CSS**

<!DOCTYPE html>
<html lang="en">
<head>
  <title>AoC Website</title>
<style>
  body {
    /* #f0f4f8 is light-blue in hex */
    background-color: #f0f4f8;
    text-align: center;
    font-family: "Comic Sans MS", cursive;
    max-width: 600px;
    margin: 40px auto;
  }
  h2 {
    color: red;
  }
</style>
</head>
<body>
  <img src="https://tryhackme.com/img/favicon.png" width="100px">
  <h2>Welcome to Wareville!</h2>
  <p>
  This town is home to the places that keep the Christmas running:
  the town hall, harbour, power grid, TBFC office, and more.
  Don't forget to visit The Rusty Packet, our local pub!
  </p>
</body>
</html>


**JavaScript**

JavaScript is at the core of modern websites. Without it, sites are static: no animations, no pop-ups, no sounds and notifications, no interactivity. A simple phishing page like the one you just saw doesn't need JavaScript, but complex apps like TryHackMe can't function without it. JavaScript is a big topic, so let's skip the details for now.

**The Site Purpose**

Once the user clicks Confirm, everything they entered is sent to the site's owners: the tools employees use, the security software installed, and their roles. The attackers clearly want to gather as much confidential information about Wareville and TBFC as possible, preparing for the attack while McSkidy is home alone! But who is behind this trick? Answer the questions below and open the next task to find out!

**Answer the questions below**

1. What language defines the structure of web pages and uses tags like <p>?

Ans : HTML

2. In the demo site (View Site → The Code — What the developer sees), what is the hex value of the page’s background (e.g., #AB2CD5)?

Ans : #fdf6e3

3. What language can be used for web page animation and interactivity?

Ans : JavaScript


**TAsk : 3 GET Bandits and Their Site**

**Meet the GET Bandits**

The GET Bandits, named for their deep specialty in web applications and cyber attacks, are a well-known duo of green Echo and red Techo who are surely behind the phishing email, the website, and the whole operation. McSkidy heard about them, and even chatted with Echo some time ago, but what's their goal now? Let's continue investigating the website, and the answer will be there sooner or later.

Echo and Techno, two hooded hacker figures, lurk in a dark alley beside a golden vault, one checking a glowing tablet.

**Locating the Website**

Before receiving HTML or CSS, your browser needs to locate the website on the World Wide Web. When you simply click **https://tbfc-holiday-2026.thm/confirm,** your browser does a lot of work, starting from DNS resolution. In short, DNS is a protocol that translates human-readable labels like **tbfc-holiday-2026.thm** (domain names) into numbers like **10.10.87.42**(IP addresses). Machines only understand IP addresses, so DNS resolution is very important - it happens every time you open any website.

**Requests and Responses**

Once your browser locates the website's IP address, it connects to it. Both your browser and billions of websites worldwide follow the rules of HTTP (Hypertext Transfer Protocol). By these rules, your browser starts with a request, such as "give me the /confirm page". The website then finds the page on its server and creates a response: the HTML, CSS, and JavaScript for that page. In summary, the whole process looks like this:

You open the URL, such as **https://tbfc-holiday-2026.thm/confirm**
Your browser resolves **tbfc-holiday-2026.thm** to **10.10.87.42 IP**
Your browser connects to the resolved IP address
Your browser gets the page from the **URL: /confirm**
Your browser requests the page via the HTTP protocol
The website responds to you with the web page content


Note : that HTTPS is a secure version of the same HTTP protocol. The requests and responses over HTTPS work the same, but the traffic between you and the server is encrypted, so no one can spy on your or the server's data.

**Digging Deeper Into HTTP**

When anyone in Wareville opened the web page, their browser made an HTTP GET request to the phishing web server. Once they clicked "Claim My Gift", their browser made another request, a POST, sending their data to the same server. Request methods are a key part of HTTP that tell the server what you want to do, such as:

**GET:** Used when you simply open the page in a web browser
**POST:** Used when you log in, send a form, add a comment, etc.
**DELETE:** Used when you want to delete a comment, user, etc.
And many other methods

Together with the requested page and HTTP method, your browser sends headers, specific lines that clarify the request. For example, the **User-Agent** header describes your browser and OS. In response, the server sends the data, its own headers, and a status code. For example, **200** means OK, and **404** means Not Found. Status codes are important to understand whether a user logged in successfully or not, and even to monitor for cyber attacks (as you will see in the next days).

**Wrapping Up**

Continue with the website by clicking the **View Site** button in Task 2, open the third tab (**The Request**), and answer the questions. Today we covered just the basics, but you will surely come back to the web topics and HTTP topics many times. See you on the next AoC day!

**Answer the questions below**

1. What is the IP address of the malicious tbfc-holiday-2026.thm domain?

Ans : 10.10.87.42

2. What User-Agent header did the browser provide?

Ans : Mozilla/5.0

3. And what status code did the web server return?

Ans : 200

