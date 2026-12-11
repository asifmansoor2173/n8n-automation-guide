# n8n + AI Agent — Why Use It and How to Build It

A practical guide to building an AI agent in n8n with a free Google Gemini key, and to understanding when an n8n workflow is worth using instead of a plain AI chat.

Tested on n8n 2.49.6 (self-hosted, Windows laptop), December 2026.

## 1. The Honest Answer: Why Use n8n When I Can Just Ask an AI?

The first workflow in this guide (Chat → AI Agent → Gemini) does the same job as opening gemini.google.com or claude.ai and typing a question. **For plain question-and-answer, n8n adds nothing.** If that is all you need, use the AI's own website.

The value of n8n appears when the AI becomes one step inside an automation that runs by itself. A chat website only answers when you type. n8n can act without you.

| Need | Plain AI chat | n8n workflow with AI |
| --- | --- | --- |
| Ask a one-off question | Best choice | Unnecessary |
| Run every hour or every morning with nobody typing | Not possible | Schedule trigger |
| React when an email arrives, a form is submitted or a webhook is called | Not possible | Gmail, Webhook and other triggers |
| Read your real data (inbox, spreadsheet, CRM) | Manual copy and paste | Connected nodes read it directly |
| Take action (apply a label, send an email, update a record) | You do it by hand | Action nodes do it automatically |
| Repeat the same process on hundreds of items | Tedious | Runs on every item automatically |
| Keep a log of what happened | No | Execution history |

**The problem n8n solves:** the AI gives you words, but something has to bring the data to the AI, and something has to act on the AI's answer. n8n is that connecting layer: trigger → fetch data → AI decides → action.

### Examples where the AI part is worth it

| Automation | How the AI helps |
| --- | --- |
| Smarter Gmail job sorter | Keyword search misses emails and catches false matches. The AI reads each email and decides whether it is really a job email, then n8n applies the jobmails label. |
| Daily job-market digest | Every morning n8n fetches news or job posts, the AI summarises them, and n8n emails you the summary. |
| Email triage | The AI classifies incoming mail as urgent, routine or spam, and n8n labels or forwards it accordingly. |
| Support or CRM notes | A webhook receives a ticket, the AI drafts a reply or a summary, and n8n saves it to the system. |

The chat workflow built below is the foundation. It teaches the three parts every AI workflow uses: a trigger, an AI Agent, and a model. Section 8 shows how to move from a chat to a real automation.

## 2. Key Concepts

| Term | Meaning |
| --- | --- |
| Chat trigger | Starts the workflow when you send a message in n8n's built-in chat panel. In the trigger picker it appears as **Chat**. On the canvas it may be labelled "When chat message received". |
| AI Agent node | The brain. It receives the message, decides whether to answer directly or call a tool, and returns the final answer. |
| Chat Model | The language model the agent uses (Gemini, OpenAI, Claude, Ollama and others). It plugs into the agent's Chat Model socket. |
| Memory | Lets the agent remember earlier messages in the same chat. |
| Tool | An extra ability the agent can choose to use, such as web search. |
| System message | Standing instructions that tell the agent who it is and how to answer. |
| Session ID | A label the chat trigger creates for each chat so memory knows which conversation a message belongs to. |

The structure looks like this:

```
Chat trigger → AI Agent
                 ├── Chat Model (Gemini)
                 ├── Memory (Simple Memory)
                 └── Tool (web search)
```

## 3. What You Need Before Starting

1. n8n running on your laptop and open at `http://localhost:5678`
2. A Google account
3. A free Google AI Studio API key (Stage 1 below)
4. Optional, only for the web search stage: a free SerpApi account

> **Note on OpenAI:** An OpenAI API key needs prepaid credit. Without credit the node fails with "Rate limit reached. You have no credits remaining". A ChatGPT subscription does not include API credit. Gemini's free tier avoids this.

## 4. Stage 1 — Get a Free Gemini API Key

1. Go to `https://aistudio.google.com`
2. Sign in with your Google account
3. Click **Get API key**, then **Create API key**
4. Copy the key and keep it safe. No credit card is needed for the free tier.

## 5. Stage 2 — Build the Basic Workflow

### Step 1 — Add the Chat trigger

1. Click **+ New Workflow**
2. Click **Add first step**
3. Search `chat`
4. Select the first result, **Chat** ("Runs the workflow when an n8n generated webchat is submitted")
5. If a list of trigger events appears, choose the one for a received chat message
6. Leave the settings at their defaults

### Step 2 — Add the AI Agent

1. Click **+** on the right side of the trigger node
2. Search `AI Agent` and select it
3. The node appears with sockets beneath it: **Chat Model**, **Memory**, **Tool**

### Step 3 — Connect the Gemini model

1. Click **+** under **Chat Model** on the AI Agent
2. Search `Google Gemini Chat Model` and select it
3. Click **Create new credential**, paste your API key and save
4. In the **Model** dropdown choose a **Flash** model (light and free-tier friendly)
5. Close the panel

### Step 4 — Write the system message

1. Double-click the **AI Agent** node
2. Under **Options**, add **System Message**
3. Paste:

```
You are a career advisor for IT and telecom professionals.
When given a job title, give: key skills, current market demand,
and 3 tips for a CV and cover letter. Keep it concise.
```

### Step 5 — Test it

1. Click **Open chat** (the chat button at the bottom of the canvas)
2. Type `Solution architect in telecom` and send
3. The nodes light up green and the reply appears in the chat panel

> **Always test from the chat panel.** The chat trigger only produces a message and a session ID when you send text in the chat window. Using Execute step on a single node gives that node no chat input.

## 6. Stage 3 — Add Memory

Memory lets you ask follow-up questions such as "and what about salary?".

1. Click **+** under **Memory** on the AI Agent
2. Select **Simple Memory**
3. Leave the defaults. It uses n8n's internal storage and needs no credentials.
4. Test from the chat panel with two related questions in a row

**If you see "No session ID found":**

1. First confirm you are running the workflow by sending a message in the chat panel, not with Execute step
2. If it still appears, open the Simple Memory node, change **Session ID** to **Define below**, and type a fixed key such as `asif-job-chat`
3. Save and test again from the chat panel

## 7. Stage 4 — Give the Agent Fresh Information with a Search Tool

Without a tool, the agent answers only from the model's built-in knowledge, which can be out of date. A search tool lets it look things up.

1. Register a free account at SerpApi and copy your API key
2. In n8n, click **+** under **Tool** on the AI Agent
3. Search `SerpApi` and select it
4. Create a credential and paste the SerpApi key
5. Update the system message to tell the agent to use it:

```
You are a career advisor for IT and telecom professionals.
Always search the web for current information before answering.
Give: key skills, current market demand, and 3 CV tips. Be concise.
```

6. Test with: `What skills are in demand for telecom solution architects in the UAE right now?`
7. After the reply, open the execution view. The tool node should be highlighted if the agent used it.

If the agent ignores the tool, make the instruction stricter: "You must use the search tool for every question."

## 8. Stage 5 — From Chat to a Real Automation (Recommended Next Step)

The chat workflow teaches the parts. The practical value comes from replacing the manual chat with a trigger and replacing the typed answer with an action. A natural next build is an AI-assisted version of your Gmail job sorter:

```
Schedule Trigger → Gmail Get Many → AI (Gemini) decides: job email? → IF → Add Label jobmails → Remove INBOX
```

In this design:

1. The Schedule Trigger runs every hour with nobody typing
2. Gmail Get Many fetches recent unread emails
3. A Gemini step reads each email's subject and sender and answers only `yes` or `no` for "is this a job-related email?"
4. An IF node routes the yes items onward
5. The existing Add Label and Remove Label nodes finish the job

This catches job emails that keyword filters miss, and it is a task a plain AI chat cannot do on its own because it needs to read your inbox and change it every hour.

## 9. Troubleshooting

| Error or symptom | Cause | Fix |
| --- | --- | --- |
| Cannot find the Chat trigger | The trigger picker lists it as plain **Chat** | Search `chat` and pick the first item |
| OpenAI: Rate limit reached, no credits remaining | The OpenAI API account has no prepaid credit | Add credit, or switch to the Google Gemini Chat Model with a free key |
| 429 or quota exceeded from Gemini | Free-tier per-minute or per-day limit reached | Wait a minute and resend, or choose a different Flash model |
| 503 Service Unavailable, model experiencing high demand | Google's model is temporarily overloaded | Pick another model in the dropdown, or turn on Retry On Fail in the AI Agent node settings (3 tries, 3000 ms wait), or resend later |
| No session ID found in Simple Memory | Workflow was run without a chat message, or the session field is unset | Send the message from the chat panel, or set Session ID to a fixed key under Define below |
| Agent answers but never uses the search tool | The prompt does not require it | Add "Always search the web before answering" to the system message |
| Model name missing from the dropdown | The key is not valid for that model | Create a new key in AI Studio and re-select |

## 10. Free Alternative: Ollama (Runs on Your Laptop)

If Gemini's free limits or outages become a problem, Ollama runs a model locally with no key, no billing and no rate limits. Install Ollama, download a small model, then in n8n use the **Ollama Chat Model** node with its default address `http://localhost:11434`. The trade-off is that it uses your laptop's memory and is slower.

## 11. Summary

| Stage | What you built | What you learned |
| --- | --- | --- |
| 1 | Free Gemini API key | AI access without paying |
| 2 | Chat → AI Agent → Gemini | The three core parts of an AI workflow |
| 3 | Simple Memory | How conversations keep context and what a session ID is |
| 4 | SerpApi search tool | How an agent decides to fetch current information |
| 5 | Plan for an AI-assisted Gmail sorter | Where n8n plus AI beats a plain chat: unattended, connected, acting on real data |
