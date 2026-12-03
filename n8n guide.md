# n8n Automation — Complete Beginner's Guide with 4 Practical Workflows

Dec 3, 2026 · @AsMans

A hands-on guide to learning n8n workflow automation by building four real automations on a local laptop. Each workflow introduces new concepts and builds on the previous one.

## Introduction — What is n8n?

n8n is a **workflow automation tool** that connects apps and services together so they act automatically without manual effort. It runs on your laptop or a server, and you build automations visually by placing and connecting nodes on a canvas.

Think of it as an assembly line: when something happens, n8n runs a series of steps to do something useful — fetch data, make decisions, send emails, call APIs — all without writing complex code.

### Core Concepts Explained

**Workflow** A workflow is one complete automation — a chain of steps from start to finish. Example: *Every morning at 8am, fetch weather data and email it to me.* That entire sequence is one workflow. Workflows are saved, named, and can be turned on or off independently.

**Node** A node is a single step inside a workflow. Each node does exactly one thing. Nodes are placed on the canvas and connected left to right. There are three types:

| Node Type | Purpose | Examples |
| --- | --- | --- |
| **Trigger** | Starts the workflow | Schedule, Webhook, Manual |
| **Action** | Does something | Send Email, HTTP Request, Write File |
| **Logic** | Makes decisions | IF, Switch, Merge, Loop |

**Connection (Edge)** The arrow drawn between two nodes is a connection. It carries data from the output of one node into the input of the next. You draw connections by clicking the small circle on the right edge of a node and dragging to the next node.

**Item** Data in n8n is always structured as **items** — individual records that flow through the workflow. An item is one JSON object. If an API returns a list of 10 records, n8n creates 10 items and processes each one through the remaining nodes.

**JSON** JSON (JavaScript Object Notation) is the data format n8n uses internally. It looks like this:

```json
{
  "name": "Asif",
  "city": "Abu Dhabi",
  "score": 95
}
```

Each piece of data has a **key** (name, city, score) and a **value**. You reference these in n8n using expressions.

**Expression** An expression lets you read data from a previous node and use it in the current node. Expressions are written inside double curly braces `{{ }}`. Examples:

- `{{ $json.name }}` → reads the `name` field from the previous node
- `{{ $json.slideshow.author }}` → reads a nested field
- `{{ $now.toFormat('dd MMM yyyy') }}` → today's date formatted nicely

To switch any input field in a node to expression mode, click the `{}` toggle on the right side of that field.

**Credential** A credential stores the login details (API key, password, OAuth token) that n8n needs to connect to an external service like Gmail or Slack. Credentials are created once under Settings and reused across workflows. n8n encrypts them — your passwords are never stored in plain text.

**Test Mode vs Active (Published) Mode**

| Mode | How to run | Behaviour |
| --- | --- | --- |
| Test | Click Execute Workflow | Runs once; shows results in each node |
| Active / Published | Flip Publish toggle | Runs automatically on every trigger event |

### The n8n Interface at a Glance

- **Canvas** — the visual space where you build workflows
- **Node panel** — opens when you click a node; shows Parameters, Input, Output tabs
- **Output tab** — shows exactly what data a node produced after running
- **Input tab** — shows what data arrived into a node from the previous one
- **Execute Workflow button** — runs the whole workflow once in test mode
- **Execute Node button** — runs just the selected node in isolation
- **Publish dropdown** — saves and activates the workflow for live use

## Flow 1 — Schedule Trigger with Data Processing

**What it does:** Every minute the workflow runs automatically, generates a timestamped message, and passes it through the nodes.

**Concepts introduced:** Schedule Trigger · Code node · No Operation node · Test mode · Data flow

---

### New Terms in This Flow

**Schedule Trigger** Starts the workflow automatically at a fixed time interval — every minute, hour, or day. In test mode, clicking Execute Workflow simulates the trigger firing once.

**Code Node** Lets you write custom JavaScript when no built-in node does what you need. Your code receives the input data and must return an array of items, each with a `json` property.

**n8n input variables** Inside a Code node, `input.first()` gets the first item from the previous node and `input.all()` gets every item. These are prefixed with a dollar sign when written in the editor: write `$input.first()` in n8n.

**No Operation Node** Does nothing — passes data through unchanged. Used as a placeholder at the end of a workflow during testing.

---

### Steps to Build

1. Click **+ New Workflow** on the dashboard
2. Click **+** on the canvas → search `Schedule Trigger` → select it
3. Set **Trigger Interval** to `Minutes`, interval = `1`
4. Click **+** out of Schedule Trigger → search `Code` → select it
5. Delete the placeholder code. Paste the following (note: use a dollar sign before `input` in the actual editor):

```
const now = new Date().toISOString();
return [{ json: { message: 'Logged at: ' + now } }];
```

6. Click **Execute Node** — Output tab shows:

```
{ "message": "Logged at: 2026-12-03T08:00:00.000Z" }
```

7. Click **+** out of Code → search `No Operation` → select it
8. Click **Execute Workflow** — all nodes light up green one by one
9. Click the Code node → check **Output tab** to see the data it produced

---

### What You Learn

- A **trigger** starts the workflow on its own — no manual action needed in production
- **Nodes** process data one step at a time, left to right across the canvas
- The **Output tab** on each node shows exactly what that node produced
- **Execute Node** tests one node in isolation without running the whole workflow
- `new Date().toISOString()` is standard JavaScript for the current timestamp

## Flow 2 — HTTP Request to a Public API with IF Branching

**What it does:** Manually triggered workflow that fetches live data from a public API, checks a condition using an IF node, and formats the result using a Set node.

**Concepts introduced:** Manual Trigger · HTTP Request · REST API · JSON navigation · IF node · Set node · Expressions

---

### New Terms in This Flow

**Manual Trigger** Starts the workflow only when you click Execute Workflow. No schedule, no webhook. Used for on-demand tasks and during testing.

**HTTP Request Node** Calls any URL on the internet and returns the response as JSON data. This is how n8n connects to any REST API without code. You set the Method (GET, POST, etc.) and the URL. The response becomes items flowing into the next node.

**REST API** A way for systems to exchange data over the internet using standard web URLs. When you call `https://httpbin.org/json`, the server returns a JSON response. n8n's HTTP Request node handles this automatically.

**GET vs POST**

- GET — fetch data from a server (reading)
- POST — send data to a server (creating or updating)

For reading data from public APIs, GET is almost always correct.

**JSON Navigation** When an API returns nested data, you navigate to the field you need using dot notation. Example: if the response is:

```
{ "slideshow": { "author": "Yours Truly" } }
```

You reach the author field with: `{{ $json.slideshow.author }}`

**IF Node** Creates a branch in the workflow. It evaluates one condition and routes items to either a True output or a False output. Only one path runs per item. The condition compares a value (using an expression) against an operation such as `is not empty`, `equals`, `contains`.

**Set Node** Adds, changes, or removes fields in the data. It does not call any external service — it only reshapes the JSON passing through. Use it to rename fields, combine values, or build a formatted string from multiple fields.

**Expression mode** Any value field in any node can be switched from plain text to expression mode by clicking the `{}` toggle on the right side of the field. In expression mode you can reference data from previous nodes using `{{ $json.fieldName }}`.

---

### Steps to Build

1. Click **+ New Workflow**
2. Add **Manual Trigger** node
3. Add **HTTP Request** node:
   - Method: `GET`
   - URL: `https://httpbin.org/json`
4. Click **Execute Node** — Output tab shows the slideshow data with `author`, `title`, `slides`
5. Add **IF** node:
   - Click the field type (String) to reveal operations
   - Value 1: `{{ $json.slideshow.author }}` (expression mode)
   - Operation: `exists`
6. The IF node shows two outputs: **True** (top) and **False** (bottom)
7. Add a **Set** node connected to the **True** output:
   - Add Field → String
   - Name: `result`
   - Value (expression): `{{ $json.slideshow.author }} made: {{ $json.slideshow.title }}`
8. Click **Execute Workflow** — watch the IF node route to True
9. Check the Set node Output tab — you will see:

```
{ "result": "Yours Truly made: Sample Slide Show" }
```

---

### Key Lesson — Navigating Unexpected API Responses

When the API response does not match your expression, the IF node routes to False. This is normal and teaches an important skill: always check the HTTP Request node's Output tab first to understand the structure of the data before writing expressions.

If your expression says `{{ $json.author }}` but the data has `{{ $json.slideshow.author }}`, n8n will find nothing and route to False. The fix is always to match your expression to the actual data structure shown in the Output tab.

---

### What You Learn

- **HTTP Request** connects to any REST API — no code, no SDK needed
- API responses become JSON items you can use in later nodes
- **Dot notation** navigates nested JSON: `$json.slideshow.author`
- **IF node** splits the workflow into two paths based on a condition
- **Set node** reshapes data — combining fields into a formatted output
- Always check the **Output tab** to understand data structure before writing expressions

## Flow 3 — Webhook: Receive and Respond

**What it does:** n8n listens at a URL you define. When you open that URL in a browser (passing a name as a query parameter), n8n receives it, builds a greeting, and sends the response back to the browser.

**Concepts introduced:** Webhook · Query parameters · Test URL vs Live URL · Respond to Webhook node · Published (Active) mode

---

### New Terms in This Flow

**Webhook** A URL that n8n creates and listens on. When any external system sends a request to that URL, n8n wakes up and runs the workflow. Webhooks are how real-world systems connect to each other — payment gateways, form submissions, chat apps, and monitoring tools all use webhooks.

**Query Parameter** Extra data attached to the end of a URL after a question mark. Example:

```
http://localhost:5678/webhook-test/greet?name=Asif
```

Here `name=Asif` is a query parameter. n8n receives it and makes it available as `$json.query.name` inside the workflow.

**Webhook Path** The word at the end of the webhook URL — in this case `greet`. You choose this name yourself in the Webhook node settings. Each workflow gets its own unique path so multiple webhooks can run on the same n8n instance without conflict.

**Test URL vs Live URL**

| Mode | URL format | How to activate |
| --- | --- | --- |
| Test | `/webhook-test/greet` | Click Listen for Test Event |
| Live | `/webhook/greet` | Flip Publish toggle |

In test mode n8n listens only once and shows you the result. In live mode it listens permanently and responds to every request.

**Respond to Webhook Node** Sends a reply back to whoever called the webhook. Without this node, the browser would wait indefinitely for a response. You set the format (JSON, text, HTML) and the content to send back.

**Respond setting on Webhook node**

- `Immediately` — n8n responds the moment the webhook fires, before any nodes run. Used for simple acknowledgements.
- `Using Respond to Webhook Node` — n8n waits until it reaches the Respond to Webhook node at the end of the workflow. Used when the response depends on what the workflow processed.

---

### Steps to Build

1. Click **+ New Workflow**
2. Add a **Webhook** node:
   - HTTP Method: `GET`
   - Path: `greet`
   - Respond: `Using Respond to Webhook Node`
3. Copy the test URL shown: `http://localhost:5678/webhook-test/greet`
4. Click **Listen for Test Event** — n8n starts waiting
5. Open a new browser tab and go to:

```
http://localhost:5678/webhook-test/greet?name=Asif
```

6. Switch back to n8n — the Webhook node received the data. Output tab shows:

```
{ "query": { "name": "Asif" } }
```

7. Add a **Set** node after Webhook:
   - Add Field → String
   - Name: `greeting`
   - Value (expression): `Hello {{ $json.query.name }}! Welcome to n8n.`
8. Add a **Respond to Webhook** node after Set:
   - Respond With: `JSON`
   - Response Body (expression): `{{ $json }}`
9. Click **Execute Workflow**
10. In the browser tab, refresh or re-visit the URL — the browser shows:

```
{ "greeting": "Hello Asif! Welcome to n8n." }
```

11. Try different names: `?name=Mohammed`, `?name=Sara` — the response changes each time
12. Click **Publish** to make it live — the URL changes from `webhook-test` to `webhook`

---

### In Production

Once published, the live URL `http://localhost:5678/webhook/greet` responds automatically to every request without any action from you. When n8n moves to a real server, the domain changes but the path stays the same:

```
https://yourcompany.com/webhook/greet
```

External systems — a website form, a payment gateway, a WhatsApp API — call this URL and n8n handles each one automatically.

---

### What You Learn

- A **webhook** is a URL that receives data from any external system
- Query parameters (`?name=Asif`) become `$json.query.name` inside n8n
- The **Respond to Webhook** node sends the processed result back to the caller
- Test mode (`webhook-test`) listens once; Published mode (`webhook`) listens forever
- This is the foundation of all real-time integrations: forms, payments, notifications

## Flow 4 — Daily Automated Email via Gmail SMTP

**What it does:** Every day at 8am, the workflow fetches data from an API, formats an email subject and body, and sends the email to your Gmail inbox automatically.

**Concepts introduced:** Credential · SMTP · App Password · Send Email node · Publishing a live workflow

---

### New Terms in This Flow

**Credential** A stored set of login details that n8n uses to connect to an external service. Credentials are created once and reused across any number of workflows. n8n encrypts them — the raw password or key is never stored in plain text and never visible after saving.

**SMTP** Simple Mail Transfer Protocol — the standard used by all email systems to send messages. Gmail, Outlook, and Yahoo all support SMTP. To send email from n8n, you configure the SMTP host, port, and your login details as a credential.

**Gmail SMTP settings**

| Setting | Value |
| --- | --- |
| Host | smtp.gmail.com |
| Port | 465 |
| SSL | ON |
| User | your Gmail address |
| Password | 16-character App Password |

**App Password** A special 16-character password that Google generates for third-party apps like n8n. It is separate from your main Gmail password and can be revoked at any time without changing your main account. It bypasses Google's OAuth requirement entirely — the simplest way to connect Gmail to n8n.

**Why not use your regular Gmail password?** Google blocks sign-ins from apps using plain passwords for security reasons. An App Password is the official workaround Google provides for exactly this use case.

**Send Email Node** n8n's built-in node for sending email via SMTP. You attach a credential and fill in To, From, Subject, and Body — using expressions to pull dynamic content from earlier nodes.

---

### Part A — Create the Gmail App Password

1. Go to `https://myaccount.google.com/security`
2. Under **How you sign in to Google**, click **2-Step Verification** and turn it ON (required before App Passwords work)
3. Go to `https://myaccount.google.com/apppasswords`
4. In the **App name** field type `n8n`
5. Click **Create**
6. Google shows a 16-character password in a yellow box — copy it immediately (shown only once)
7. Remove the spaces before using it in n8n

---

### Part B — Create the SMTP Credential in n8n

1. Go to `http://localhost:5678/credentials`
2. Click **Add Credential** → search `SMTP` → select it
3. Fill in the fields as per the SMTP settings table above
4. Paste the 16-character App Password (no spaces) into the Password field
5. Click **Save** — n8n tests the connection and shows **Connection tested successfully**

---

### Part C — Build the Workflow

1. Click **+ New Workflow**
2. Add **Schedule Trigger**:
   - Trigger Interval: `Days`
   - Hour: `8`, Minute: `0`
3. Add **HTTP Request**:
   - Method: `GET`
   - URL: `https://httpbin.org/json`
4. Click Execute Node — confirm slideshow data appears in Output
5. Add **Set** node — add two String fields:
   - Name: `Subject`, Value (expression): `Your Daily Brief - {{ $now.toFormat('dd MMM yyyy') }}`
   - Name: `Body`, Value (expression): `Good morning! Title: {{ $json.slideshow.title }} by {{ $json.slideshow.author }}`
6. Add **Send Email** node:
   - Credential: select the SMTP credential you created
   - From Email: your Gmail address
   - To Email: your Gmail address
   - Subject (expression): `{{ $json.Subject }}`
   - Text (expression): `{{ $json.Body }}`
7. Click **Execute Node** on the Send Email node
8. Check your Gmail inbox — the email should arrive within seconds

---

### Part D — Activate for Daily Delivery

1. Click **Save**
2. Click the **Publish** dropdown → select Publish
3. The workflow is now live — every day at 8:00am n8n will run it automatically

---

### What You Learn

- **Credentials** store login details securely — created once, reused everywhere
- **SMTP** is the universal email sending protocol — works with any email provider
- **App Password** is the correct way to connect Gmail to third-party tools
- **Send Email** node sends real email using just a credential and four fields
- **Publishing** a workflow makes it run automatically without any manual action
- `{{ $now.toFormat('dd MMM yyyy') }}` is an n8n expression for today's date

## Quick Reference

### Glossary of Key Terms

| Term | Definition |
| --- | --- |
| Workflow | A complete automation — a named chain of nodes from trigger to final action |
| Node | A single step in a workflow; does exactly one thing |
| Trigger | A node that starts the workflow (Schedule, Webhook, Manual) |
| Connection | The arrow between two nodes; carries data from one to the next |
| Item | One JSON record flowing through the workflow |
| JSON | The data format n8n uses internally — key/value pairs in curly braces |
| Expression | Dynamic value using `{{ }}` syntax to reference data from previous nodes |
| Credential | Encrypted login details stored in n8n for connecting to external services |
| Canvas | The visual workspace where you build workflows |
| Execute Workflow | Runs the whole workflow once in test mode |
| Execute Node | Runs just the selected node in isolation |
| Output tab | Shows what data a node produced after running |
| Input tab | Shows what data arrived into a node |
| Publish | Saves and activates a workflow for automatic live execution |
| SMTP | Email sending protocol; used by the Send Email node |
| App Password | Google-generated password for third-party app access to Gmail |
| webhook-test | Test-mode webhook URL; listens once per click |
| webhook | Live webhook URL; listens permanently after publishing |
| Query parameter | Data appended to a URL after `?` — becomes `$json.query.name` in n8n |
| REST API | A web interface for exchanging data; called with the HTTP Request node |

---

### Expression Cheat Sheet

| What you want | Expression |
| --- | --- |
| Field from previous node | `{{ $json.fieldName }}` |
| Nested field | `{{ $json.slideshow.author }}` |
| First item in an array | `{{ $json.items[0].title }}` |
| Today's date (formatted) | `{{ $now.toFormat('dd MMM yyyy') }}` |
| Current timestamp (ISO) | `{{ $now.toISO() }}` |
| Webhook query parameter | `{{ $json.query.name }}` |
| Field from a specific node | `{{ $node["Node Name"].json.fieldName }}` |
| Workflow name | `{{ $workflow.name }}` |

---

### Node Reference

| Node | Type | What it does |
| --- | --- | --- |
| Schedule Trigger | Trigger | Starts workflow on a time interval |
| Manual Trigger | Trigger | Starts workflow when you click Execute |
| Webhook | Trigger | Starts workflow when a URL is called |
| HTTP Request | Action | Calls any REST API and returns the response |
| Set | Action | Adds, changes, or removes data fields |
| Code | Action | Runs custom JavaScript |
| Send Email | Action | Sends email via SMTP |
| IF | Logic | Routes items to True or False branch |
| Switch | Logic | Routes items to one of many branches |
| Merge | Logic | Combines data from two branches |
| Respond to Webhook | Action | Sends a reply to a webhook caller |
| No Operation | Utility | Does nothing — passes data through |

---

### Test Mode vs Production — Summary

| Aspect | Test Mode | Published (Production) |
| --- | --- | --- |
| How to run | Click Execute Workflow | Trigger fires automatically |
| Runs | Once | Every time the trigger fires |
| Webhook URL | `/webhook-test/path` | `/webhook/path` |
| n8n must be open | Yes | No (runs in background) |
| Use case | Building and debugging | Real automation |

## How to Upload This Document to GitHub

GitHub is a platform for storing and sharing files publicly or privately. Uploading your n8n guide there makes it accessible from anywhere and version-controlled.

---

### Step 1 — Create a GitHub Account (if you don't have one)

1. Go to `https://github.com`
2. Click **Sign up** and create a free account
3. Verify your email address

---

### Step 2 — Create a New Repository

A repository (repo) is a folder on GitHub that holds your files.

1. Log in to GitHub
2. Click the **+** icon (top right) → **New repository**
3. Fill in:
   - **Repository name**: `n8n-automation-guide`
   - **Description**: `Beginner's guide to n8n workflow automation with 4 practical examples`
   - **Visibility**: Public (so anyone can read it) or Private (only you)
4. Tick **Add a README file**
5. Click **Create repository**

---

### Step 3 — Export This Document as Markdown

1. In this document, click the **Export** or **Download** button (top right of the doc)
2. Choose **Markdown (.md)** format
3. Save the file to your laptop as `n8n-guide.md`

Alternatively, copy all the text from this document, open Notepad (Windows) or TextEdit (Mac), paste it, and save as `n8n-guide.md`.

---

### Step 4 — Upload the File to GitHub (Browser method — no coding needed)

1. Open your repository on GitHub (`https://github.com/yourusername/n8n-automation-guide`)
2. Click **Add file** → **Upload files**
3. Drag and drop your `n8n-guide.md` file onto the upload area, or click **choose your files**
4. At the bottom under **Commit changes**:
   - Add a message: `Add n8n beginner guide`
5. Click **Commit changes**
6. The file is now live on GitHub

---

### Step 5 — View Your Document Online

GitHub automatically renders Markdown files beautifully. Click on `n8n-guide.md` in your repository and it will display as a formatted document with headings, tables, and code blocks — readable by anyone with the link.

Share the link in this format:

```
https://github.com/yourusername/n8n-automation-guide/blob/main/n8n-guide.md
```

---

### Optional — Install Git for Future Updates

If you plan to update the guide regularly, install Git on your laptop and use these commands:

```
git clone https://github.com/yourusername/n8n-automation-guide
cd n8n-automation-guide
# edit n8n-guide.md, then:
git add n8n-guide.md
git commit -m "Update guide with new flows"
git push
```

This syncs your local edits back to GitHub. For now, the browser upload method in Step 4 is sufficient.

---

### Troubleshooting

| Issue | Fix |
| --- | --- |
| File not showing as formatted | Make sure the filename ends in `.md` not `.txt` |
| Cannot upload | Check you are logged in and on the right repository |
| Commit button greyed out | Add a commit message in the box above the button |
| Want to update the file | Click the file → pencil icon to edit directly on GitHub |
