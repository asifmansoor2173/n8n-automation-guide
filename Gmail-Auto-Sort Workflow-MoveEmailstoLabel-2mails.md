# Gmail Auto-Sort Workflow — Move Job Emails to a Label

Dec 3, 2026 · @AsMans

An n8n workflow that automatically finds unread job-related emails in Gmail, applies a label, and archives them out of the Inbox — running every hour without any manual action.

## Overview

This workflow runs every hour, searches Gmail for unread job-related emails, applies a `jobmails` label to each one, and removes them from the Inbox — keeping your main Inbox clean while all job emails are organised in one place.

```
Schedule Trigger → Gmail Get Many → Gmail Add Label → Gmail Remove from Inbox
```

| Node | Type | What it does |
| --- | --- | --- |
| Schedule Trigger | Trigger | Fires every hour automatically |
| Gmail Get Many | Action | Searches for unread job-related emails |
| Gmail Add Label | Action | Applies the jobmails label to each email |
| Gmail Remove Label | Action | Removes the INBOX label to archive the email |

## Prerequisites

Complete both of these before building the workflow.

**1. Create the jobmails Label in Gmail**

1. Open `https://mail.google.com`
2. In the left sidebar scroll down and click **+ Create new label**
3. Type `jobmails` and click **Create**
4. The label appears in the left sidebar — it is empty for now

**2. Set up Gmail OAuth2 Credential in n8n**

The Gmail node requires OAuth2 — not the SMTP App Password used for sending email. OAuth2 gives n8n full read/write access to your Gmail.

1. Go to `https://console.cloud.google.com` and sign in
2. Create a project named `n8n-gmail` (or use your existing one)
3. Go to **APIs & Services → Library** → search `Gmail API` → click **Enable**
4. Go to **APIs & Services → OAuth Consent Screen** → click **Get Started**
   - App name: `n8n`, User support email: your Gmail
   - Audience: **External**
   - Accept Google's User Data Policy → click **Create**
5. Go to **Audience** in the left menu → scroll to **Test Users** → click **+ Add Users** → add your Gmail → click **Save**
6. Go to **APIs & Services → Credentials** → click **+ Create Credentials → OAuth Client ID**
   - Application type: **Web application**
   - Name: `n8n local`
   - Authorised redirect URIs: `http://localhost:5678/rest/oauth2-credential/callback`
   - Click **Create** → copy the **Client ID** and **Client Secret**
7. In n8n go to `http://localhost:5678/credentials` → **Add Credential** → search `Gmail` → select **Gmail OAuth2 API**
8. Paste the Client ID and Client Secret → click **Sign in with Google**
9. Select your Gmail account → click **Advanced → Go to n8n (unsafe)** → click **Allow**
10. n8n shows **Account Connected** ✅

## Node 1 — Schedule Trigger

Starts the workflow automatically every hour without any manual action.

1. Click **+ New Workflow** on the n8n dashboard
2. Click **+** on the canvas → search `Schedule Trigger` → select it
3. Configure:
   - **Trigger Interval**: `Hours`
   - **Hours Between Triggers**: `1`
4. Click outside the node to close the settings

> **What this means:** Once the workflow is Published, n8n will fire this trigger every hour — 24 times a day — and run the entire workflow automatically. In test mode, clicking Execute Workflow simulates one trigger firing.

## Node 2 — Gmail: Search for Job Emails

Searches your Gmail inbox for unread emails matching job-related keywords in the subject line or from specific senders.

1. Click **+** out of the Schedule Trigger → search `Gmail` → select it
2. Configure:
   - **Credential**: select your Gmail OAuth2 account
   - **Resource**: `Message`
   - **Operation**: `Get Many`
   - **Return All**: toggle **ON** (fetches all matches, not just 50)
   - **Simplify**: toggle **ON** (cleaner output)
3. Click **+ Add Filter** → select **Query**
4. Paste the search query:

```
is:unread (subject:job OR subject:vacancy OR subject:hiring OR subject:recruitment OR subject:opportunity OR from:naukri.com OR from:linkedin.com OR from:bayt.com OR from:gulftalent.com OR from:indeed.com)
```

5. Click **Execute Node** to test — the Output tab will list all matching emails

**Understanding the query syntax:**

| Syntax | What it matches |
| --- | --- |
| `is:unread` | Only unread emails (avoids reprocessing) |
| `subject:job` | Emails with "job" in the subject line |
| `from:linkedin.com` | Emails sent from any LinkedIn address |
| `OR` | Matches either condition |
| `( )` | Groups conditions together |

> **Important:** Each time the workflow runs, it fetches only unread emails. Once n8n archives them (Node 4), they are marked as not in Inbox and will not be picked up again on the next run.

## Node 3 — Gmail: Apply the jobmails Label

Applies the `jobmails` label to every email that Node 2 found. n8n automatically processes each email one by one — this node runs once per email item.

1. Click **+** out of Node 2 → search `Gmail` → select it
2. Configure:
   - **Credential**: select your Gmail OAuth2 account
   - **Resource**: `Message`
   - **Operation**: `Add Label`
   - **Message ID**: click the `{}` expression toggle → type:

     ```
     {{ $json.id }}
     ```
   - **Label Names or IDs**: type `jobmails`
3. Click **Execute Node**

The Output tab will show a list of items — one per email processed — confirming the label was applied.

> **What `{{ $json.id }}` means:** This expression reads the `id` field from each email item coming from Node 2 and passes it to this node. n8n loops through all 203 emails automatically — you do not need to write any loop logic.

## Node 4 — Gmail: Archive from Inbox

Removes the `INBOX` label from each email — this is how Gmail archiving works. The email stays in Gmail and is visible under `jobmails`, but disappears from the main Inbox.

1. Click **+** out of Node 3 → search `Gmail` → select it
2. Configure:
   - **Credential**: select your Gmail OAuth2 account
   - **Resource**: `Message`
   - **Operation**: `Remove Label`
   - **Message ID**: click the `{}` expression toggle → type:

     ```
     {{ $json.id }}
     ```
   - **Label Names or IDs**: type `INBOX` (must be uppercase)
3. Click **Execute Node**

After this runs, open Gmail — the job emails should no longer appear in your Inbox and will be visible only under the `jobmails` label in the left sidebar.

> **Why INBOX in uppercase?** `INBOX` is a system label in Gmail — it must be written in uppercase exactly as shown. User-created labels like `jobmails` are lowercase as you named them.

## Activate the Workflow

1. Click **Save** (Ctrl+S)
2. Give the workflow a clear name — click the title at the top and type `Gmail Job Email Sorter`
3. Click the **Publish** dropdown → select **Publish**
4. The workflow is now live — it will run every hour automatically

**Verify it is working:**

1. Open `https://mail.google.com`
2. In the left sidebar click **jobmails**
3. You should see all the job emails that were moved during your test run
4. Your main **Inbox** should be clear of those emails
5. Any new job emails arriving in the next hour will be automatically moved

**Check the execution history:**

1. In n8n click the workflow name in the dashboard
2. Click **Executions** (top right of the canvas)
3. Each hourly run is listed with its status (Success / Error) and how many items were processed
4. Click any execution to see exactly which emails were processed in that run

## Customising the Search Query

Edit the query in Node 2 at any time to add or remove keywords and senders.

**Add more subject keywords:**

```
is:unread (subject:job OR subject:vacancy OR subject:hiring OR subject:recruitment OR subject:opportunity OR subject:opening OR subject:position OR subject:career)
```

**Add specific sender domains:**

```
from:naukri.com OR from:linkedin.com OR from:bayt.com OR from:gulftalent.com OR from:indeed.com OR from:monster.com OR from:dubizzle.com
```

**Add a specific recruiter email address:**

```
from:recruiter@companyname.com
```

**Combined full query example:**

```
is:unread (subject:job OR subject:vacancy OR subject:hiring OR subject:recruitment OR subject:opportunity OR from:naukri.com OR from:linkedin.com OR from:bayt.com OR from:gulftalent.com OR from:indeed.com OR from:recruiter@companyname.com)
```

**Query syntax reference:**

| Syntax | Purpose |
| --- | --- |
| `is:unread` | Only unread emails |
| `subject:word` | Subject line contains this word |
| `from:domain.com` | From any address at this domain |
| `from:email@domain.com` | From one specific address |
| `OR` | Match either condition |
| `( )` | Group conditions |
| `-subject:word` | Exclude emails with this subject word |

## Adding a Second Gmail Account (Parallel Branch)

To monitor a second Gmail account in the same workflow, you add a parallel branch from the Schedule Trigger — both branches run simultaneously every hour.

---

### What the final workflow looks like

```
                    Branch 1 (Account 1)
                    Get Many → Add Label → Remove INBOX
Schedule Trigger ──┤
                    Branch 2 (Account 2)
                    Get Many → Add Label → Remove INBOX
```

---

### Step 1 — Add Second Gmail as Test User in Google Cloud

Since your OAuth app is in Testing mode, every Gmail account must be added as a Test User before it can connect.

1. Go to `https://console.cloud.google.com`
2. Make sure your `n8n-gmail` project is selected at the top
3. Go to **APIs & Services → OAuth Consent Screen → Audience**
4. Scroll to **Test Users** → click **+ Add Users**
5. Type your second Gmail address → click **Save**

---

### Step 2 — Create Second Gmail OAuth2 Credential in n8n

1. Go to `http://localhost:5678/credentials`
2. Click **Add Credential** → search `Gmail` → select **Gmail OAuth2 API**
3. Use the **same Client ID and Client Secret** as your first Gmail credential
4. Click **Sign in with Google** → select your second Gmail account
5. Click **Advanced → Go to n8n (unsafe)** → click **Allow**
6. Rename the credential to `Gmail - Account 2` so you can tell them apart
7. You should see **Account Connected** ✅

---

### Step 3 — Fix the Workflow to Run in Parallel

If you added the second Get Many node in sequence (chained after the first), follow these steps to correct it:

**Disconnect the wrong connection:**

1. Click the arrow between `Schedule Trigger` and the second `Get Many` node
2. Press **Delete** to remove that connection

**Create two parallel connections from Schedule Trigger:**

1. Hover over the **Schedule Trigger** node — a small circle appears on its right edge
2. Drag from that circle to `Get Many messages` (Account 1 node)
3. Hover over Schedule Trigger again — drag **another connection** from the same circle to `Get Many messages1` (Account 2 node)
4. Schedule Trigger now has **two arrows** coming out of it

**Reposition nodes for clarity:**

1. Click and drag `Get Many messages1` and its connected nodes **downward** on the canvas
2. This makes the two parallel branches visually clear

---

### Step 4 — Add Label and Remove INBOX Nodes for Account 2

The second branch needs its own Add Label and Remove Label nodes using the Account 2 credential.

**Add Label node (Account 2):**

1. Click **+** out of `Get Many messages1`
2. Search `Gmail` → select it
3. Configure:
   - **Credential**: `Gmail - Account 2`
   - **Resource**: `Message`
   - **Operation**: `Add Label`
   - **Message ID** (expression): `{{ $json.id }}`
   - **Label Names or IDs**: `jobmails`

**Remove Label node (Account 2):**

1. Click **+** out of the Add Label node above
2. Search `Gmail` → select it
3. Configure:
   - **Credential**: `Gmail - Account 2`
   - **Resource**: `Message`
   - **Operation**: `Remove Label`
   - **Message ID** (expression): `{{ $json.id }}`
   - **Label Names or IDs**: `INBOX`

---

### Step 5 — Verify and Publish

1. Make sure the `jobmails` label exists in **both** Gmail accounts
2. Click **Execute Workflow** — both branches run simultaneously
3. Check both Gmail inboxes — job emails should be moved in both accounts
4. Click **Save** → click **Publish**

> **Important:** The `jobmails` label must be created manually in each Gmail account before the workflow runs. If the label does not exist in Account 2, the Add Label node will throw an error.

## Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| Unable to sign without access token | SMTP credential used instead of OAuth2 | Create a Gmail OAuth2 credential and select it in all Gmail nodes |
| Access Denied during Google sign-in | Gmail not added as Test User | Go to Google Cloud Console → Audience → Test Users → add your Gmail |
| 0 emails found in Node 2 | Query does not match your email subjects | Check actual subject lines in Gmail and adjust the query keywords |
| Label not found error in Node 3 | Label name mismatch | Make sure `jobmails` label exists in Gmail exactly as typed |
| INBOX label error in Node 4 | Lowercase used | Change to uppercase `INBOX` exactly |
| Workflow runs but emails still in Inbox | Workflow not Published | Click Publish — test mode runs only once manually |
| Same emails processed repeatedly | `is:unread` missing from query | Add `is:unread` at the start of the query |
| Node shows orange/grey not green | Node not yet executed | Click Execute Node on that specific node to test it |
