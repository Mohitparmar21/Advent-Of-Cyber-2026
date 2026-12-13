**Day : 12 Last Cookie Standing**

**Help McSkidy find a race condition causing duplicate investigation tokens.**

**Task 1 : Introduction**

**The Story**

McSkidy’s Christmas season is not going as planned. Wareville should be full of lights, music, hot drinks, and last-minute gift shopping.
Instead, the streets are quiet, the SOC Hall glows in the darkness, and suspicious web traffic moves across the town like footprints in fresh snow.

At first, the attacks seemed random: hidden pages, broken access controls, suspicious login attempts, and unusual web requests. As more alerts arrive, 
however, a pattern begins to emerge. The GET Bandits are systematically working through Wareville’s web applications, testing them endpoint by endpoint.
McSkidy monitoring suspicious web traffic in Wareville.

**One system in particular catches McSkidy’s attention: the Wareville Incident Review Portal.**

The portal helps McSkidy review suspicious activity reports during the ongoing holiday incident.
Its AI-assisted incident reviewer classifies each report and recommends whether a temporary investigation token should be issued.
Under normal conditions, each report should receive only one token.

However, the portal records reveal something unusual: a single report has generated multiple valid investigation tokens.
Rather than bypassing security checks, the GET Bandits exploited a timing flaw in the backend's token-generation process.

This is a **race condition**, where concurrent requests can pass the same validation before the system updates its state, 
allowing an operation intended to occur once to execute multiple times.

In this room, you will help McSkidy investigate how the GET Bandits exploited this vulnerability to generate multiple investigation tokens from a single report.

**Learning Objectives**

By the end of this room, you will be able to:

Explain how race conditions occur when concurrent requests access and modify the same backend state.
Identify the sensitive web request responsible for issuing an investigation token.
Use a Python script to test an endpoint with concurrent requests and confirm vulnerable behaviour.


**Task: 2 Race Condition**

**What Is a Race Condition?**

Before investigating the portal, it helps to understand the bug through a simpler example. Imagine that McSkidy has baked one final Christmas cookie and left it inside the SOC Hall.
Two elves try to claim it almost at the same time. Each request first checks whether the cookie is still available, and because the system has not yet recorded the first claim, both checks return yes.
The result is that both elves are told they have successfully claimed the same cookie, even though only one exists.

Two elves requesting the same cookie simultaneously.

This is the basic idea behind a race condition: multiple requests interact with the same resource before the application finishes updating its state. 
In a web application, this often involves checking whether an action is allowed, acting, and then recording the state change.
Each step may appear correct in isolation, but the timing between them can allow an action that should happen only once to occur multiple times.

In the Wareville Incident Review Portal, the backend follows a similar sequence:

1. Check whether the report already has an investigation token.
2. Generate the investigation token.
3. Mark the report as processed.
The GET Bandits are not manipulating the AI-assisted reviewer. The classifier analyses the report and recommends
whether an investigation token should be issued, but the backend controls token creation.

The race condition occurs because multiple requests can pass the initial check before the report is marked as processed,
allowing more than one token to be generated.

**Exploring the Portal**

Open the Wareville Incident Review Portal at http://MACHINE_IP/ using the browser in the AttackBox. 
The portal should display a suspicious report that the AI-assisted reviewer has classified as high risk:


**Risk level: High**
**Recommendation:** Issue investigation token
**Reason:** Multiple failed login attempts from an unknown IP were detected during the Christmas outage.
**The recommendation is advisory**; the backend still determines whether a token can be created. Click Issue Investigation Token once.
If the request is approved, the portal generates a temporary token, and the report status changes from:

Before: Token issued: No
After:  Token issued: Yes

Click Issue Investigation Token again. The backend should reject the second attempt because the report already has a token.
This confirms that the application prevents duplicate tokens when requests are processed sequentially.

Before continuing, click Reset Lab to restore the report to its initial state and verify that the investigation token has been removed. 
You are now ready to investigate what happens when multiple requests arrive almost simultaneously.

**Finding the Sensitive Request**

When you click Issue Investigation Token, the browser sends a request to the portal's backend. 
In simple terms, the request tells the server to perform the token-generation action:

**POST /api/reports/12/issue-token**

**Let's break it down:**

**POST** tells the server to perform an action that may change application data.
**/api/reports/12/issue-token** identifies the token-generation endpoint.
**12** is the ID of the report being processed.
The response contains the newly generated investigation token.

Before this request, the report has no token. After the request, the report should have exactly one token and be marked as processed.

**Sending Concurrent Requests**

Now let's test what happens when multiple requests reach the backend almost simultaneously.

Instead of clicking the button repeatedly, use this Python script from the AttackBox:


import concurrent.futures
import requests

URL = "http://MACHINE_IP/api/reports/12/issue-token"

def issue_token():
    response = requests.post(URL)
    return response.json()

with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
    results = list(executor.map(lambda _: issue_token(), range(10)))

for result in results:
    print(result)



The script sends ten requests concurrently, attempting to trigger the token-generation action before the backend updates the report state.

After running it, return to the portal, refresh the report, and inspect the Token History table.

In a correctly protected application, only one request should generate a token. In the vulnerable portal, multiple requests may succeed, 
allowing several valid investigation tokens to be created for the same report.
Concurrent HTTP POST requests exploiting a race condition to generate duplicate investigation tokens.

**What Happened?**

**Expected behaviour:**

The backend should allow only one request to generate an investigation token. Once the report is processed, any subsequent attempt should be rejected.

The application must preserve a simple rule: **One report can have only one valid investigation token.**

**Actual behaviour:**

During the concurrent test, multiple requests passed the initial validation before the report state was updated. As a result,
the backend generated several valid investigation tokens for the same report.
This demonstrates a race condition in the backend's token-generation logic. 
The AI-assisted reviewer provided the recommendation as intended, but the application failed to enforce the one-token-per-report rule

**How Do We Fix It?**

Preventing this race condition requires the backend to enforce the token-generation rule safely, even when multiple requests arrive simultaneously.

Common mitigations include:

**Atomic operations:** Handle validation and state changes as a single indivisible operation, preventing other requests from interfering between these steps.
**Database locking:** Coordinate concurrent access to prevent multiple requests from processing the same report simultaneously.
**Transactions and uniqueness constraints:** Maintain consistent database records and enforce the one-token-per-report rule.
**Idempotency controls:** Ensure that repeated requests for the same logical operation do not generate additional tokens.

Regardless of the mitigation used, the backend must guarantee that only one investigation token can be issued per report, even under concurrent requests.


**Answer the questions below**

1. What type of vulnerability can happen when multiple requests interact with the same resource at nearly the same time?

Ans : Race condition

2. What makes a race condition possible when several requests reach the same resource before the backend updates its state?

Ans : Timing

3. How many investigation tokens should one report generate?

Ans : One

4. What HTTP method is used to issue the token?

Ans : POST

5. Is the AI classifier the root cause of this vulnerability (yea/nay)?

Ans : Nay

6. What flag is revealed after you generate multiple investigation tokens for the same report?

Ans : THM{one_token_too_many}


**Task : 3 The Race is Over**

McSkidy uncovered the GET Bandits' trick: a race condition in the portal's backend that allowed multiple investigation tokens to be issued for a single report.

**Key takeaway:** AI can recommend an action, but the backend must enforce security rules consistently, even when multiple requests arrive simultaneously.

**What's Next?**

Ready to continue your web hacking journey? Build on what you've learned today with these recommended rooms:

Web Application Basics - Strengthen your understanding of HTTP requests and web applications.
OWASP Juice Shop - Practise exploiting common web application vulnerabilities.
