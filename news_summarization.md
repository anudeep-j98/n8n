# Build an AI-Powered News Summarization Agent in n8n
Artificial Intelligence is changing how we consume information. Instead of reading dozens of news articles every morning, imagine chatting with an AI assistant that fetches the latest news, summarizes it, ranks the most important stories, answers follow-up questions, and emails you a beautiful news digest automatically.

In this tutorial, we'll build exactly that using n8n and its AI Agent node.

## What We Are Building
The workflow performs the following tasks:

✅ Fetches the latest news from a News API

✅ Summarizes all news into 5 concise bullet points

✅ Allows users to chat with the news

✅ Identifies the Top Headline of the Day

✅ Sends a professionally formatted email digest

## Workflow Architecture
The workflow consists of a Chat Trigger connected to an AI Agent node.
The AI Agent has four important connections:
- Chat Model
- Memory
- getnews Tool
- sendmail Tool

This architecture makes the workflow extremely modular and easy to extend.

## Workflow Overview
<img width="929" height="393" alt="image" src="https://github.com/user-attachments/assets/337f538f-ec0a-4a58-bafd-b6241ba274e0" />

Simplified workflow shown below
```
User
   │
   ▼
Chat Trigger
   │
   ▼
AI Agent
   │
   ├────────► OpenAI Chat Model
   │
   ├────────► Simple Memory
   │
   ├────────► getnews Tool
   │
   └────────► sendmail Tool
```
Everything revolves around the AI Agent.

Instead of manually connecting dozens of IF nodes, Switch nodes, HTTP Requests, and Functions, we allow the LLM to reason about which tool should be used.

## Project Goals
Our AI assistant should be capable of:
1. Fetch Latest News
Whenever the user asks:
```"What's happening today?"```
The agent should call the News API.

2. Summarize News
Instead of showing 50 articles, the AI summarizes everything into
- 5 important bullet points
- Simple language
- No unnecessary details

3. Chat With News
The workflow doesn't simply summarize.
It remembers the fetched articles.
Users can ask:
```Which company had the biggest announcement?``
The AI answers conversationally.

4. Rank News by Importance
The AI analyzes all retrieved articles and determines:
- Global impact
- Popularity
- Recency
- Relevance
Finally it chooses ```Today's Top Headline```

5. Email the News Digest
Finally the workflow formats everything into a clean email and sends it using Gmail.


## Worflow
Automation is triggered using a chat. Major work heppens with AI Agent node of n8n. So lets deep dive within this

### Understanding the AI Agent Node
The AI Agent is the brain of the workflow.

Unlike traditional automation nodes that follow predefined logic, the AI Agent can reason, plan, decide, and execute tasks dynamically.

Think of it as a project manager. Instead of hardcoding, The AI Agent decides this automatically.

An AI Agent is composed of three major components.
AI Agent = Brain + Memory + Tools

#### Component 1 — Brain (LLM)
The Chat Model attached to the AI Agent acts as the brain.
Its responsibilities include:
- Understanding user intent
- Planning tasks
- Deciding which tool to call
- Reading tool outputs
- Generating summaries
- Ranking news
- Producing conversational responses
- Creating email content
In our workflow, the connected OpenAI Chat Model performs all of this reasoning.

Without a Chat Model, the AI Agent has no intelligence—it cannot interpret requests, decide on actions, or generate natural language.

##### Example
User asks
What's today's news?
The LLM internally reasons:
```
Need latest news.

↓

Use getnews tool.

↓

Read articles.

↓

Summarize.

↓

Return answer.
```

#### Component 2 — Memory
The AI Agent also has a Simple Memory node connected. Memory allows the AI to retain context between messages. without memory, Agen cannot get users name and his email address to share the news digest which he shared earlier. agent can also not answer any questions related to news which is shared

#### Component 3 — Tools
Tools enable the AI Agent to interact with external systems and perform actions beyond text generation.
Think of the LLM as someone sitting at a computer without internet access, but it cannot fetch live news or send emails by itself.
Tools give the AI real-world capabilities.
In this workflow, the AI Agent has access to two tools:

1. getnews
This tool makes an HTTP request to a News API and retrieves the latest news articles.
In this project we are using ```https://newsapi.org/v2/top-headlines``` API.
Need to create API key with all the required parameters which needs to be passed.
Below attached image shows the parameters which I am passing. Values are automatically defined by model

<img width="405" height="958" alt="image" src="https://github.com/user-attachments/assets/3ed9bb4b-5a6b-4ce9-83c2-f20a932402be" />

For more informatio of parameter and API check out NewsAPI doc - https://newsapi.org/docs/endpoints/top-headlines

Responsibilities of this tool include:
- Call the News API
- Receive JSON response
- Return structured news data to the AI Agent

2. sendmail
After summarizing and formatting the news digest, the AI Agent invokes the sendmail tool to deliver the content via email.
The AI determines:
- When an email should be sent
- What content should be included
- How it should be formatted
The tool handles the actual email delivery.


### How Data Flows Through the Workflow
Let's walk through what happens when a user asks:
```Give me today's news on sports and email me the summary```
#### Step 1 — Chat Trigger
The Chat Trigger captures the user's message and passes it to the AI Agent.

#### Step 2 — AI Agent Reads the Prompt
The AI Agent sends the user's request to the connected Chat Model. The model interprets the intent:
```
Need latest news.

Need summary.

Need email.

Need ranking.
```

#### Step 3 — Tool Selection
The AI Agent determines that it requires external information, so it invokes the getnews tool.
```
AI Agent

↓

Call getnews
```

#### Step 4 — getnews Executes
The getnews tool sends an HTTP GET request to the News API and retrieves the latest articles in JSON format.
Example response:
```
{
  "articles": [
    {
      "title": "...",
      "description": "...",
      "source": "BBC"
    }
  ]
}
```

#### Step 5 — Tool Returns Data
The retrieved JSON is returned to the AI Agent.
```
News API

↓

JSON Articles

↓

AI Agent
```

#### Step 6 — LLM Processes the News
Using the Chat Model, the AI Agent:
- Reads all articles
- Identifies key themes
- Removes duplicates
- Ranks stories by importance
- Selects the top headline
- Produces a five-point summary

#### Step 7 — Memory Update
The AI Agent stores relevant conversation context in the connected Simple Memory.

#### Step 8 — Email Request
Since the user also requested an email, the AI Agent invokes the sendmail tool.
```
AI Agent

↓

sendmail
```

#### Step 9 — Email Sent
The sendmail tool formats and sends the digest to the configured recipient.

Below screenshot shows the complete data flow
<img width="1226" height="471" alt="image" src="https://github.com/user-attachments/assets/bd670c46-e631-4428-b749-9db0d99d65c7" />

One can check the logs for data flow and input and output of final openAI chat model API.

Final mail will be sent to users mail id from the authenticated gmail. Below shows the screenshot of mail digest
<img width="939" height="1064" alt="image" src="https://github.com/user-attachments/assets/174f6366-ca60-4cef-a146-04b3b2dda50c" />








