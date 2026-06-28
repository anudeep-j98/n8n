# n8n Guide: Introduction, Workflows, Nodes & Data Flow

# 🚀 Introduction to n8n

Modern applications generate thousands of repetitive tasks every day:

* Sending emails
* Saving form submissions
* Updating spreadsheets
* Calling APIs
* Processing AI prompts
* Moving files between applications

Doing these tasks manually wastes time and increases the chances of human error.

This is where **workflow automation** comes in.

One of the most powerful open-source automation platforms available today is **n8n**.

In this article, we'll learn:

* What workflow automation is
* Why automation matters
* What n8n is
* Types of workflows
* Nodes in n8n
* How data flows through workflows
* JSON data representation
* Expressions
* Flow Control Nodes
* Installation methods

This is the first article of a complete **Beginner to Advanced n8n Series**.

---

# What is Workflow Automation?

A **workflow** is simply a sequence of tasks performed in a logical order to accomplish a goal.

Example:

```
Receive Email
      ↓
Extract Attachment
      ↓
Upload to Google Drive
      ↓
Notify Slack
      ↓
End
```

Instead of remembering every step manually, the computer performs them automatically.

Think of it as a flowchart where every block performs one task.

A workflow consists of:

* **Nodes** → Individual tasks
* **Edges (Connections)** → Show how tasks are connected

```
A → B → C → END
```

or

```
Start
  |
Task A
  |
Task B
  |
Task C
  |
 Finish
```

---

# Why Do We Need Automation?

There are two ways to execute repetitive tasks.

## Manual Execution

```
Open Email
Download File
Rename File
Upload File
Notify Team
```

Every time you repeat these steps manually, you spend time and may accidentally skip one.

Problems:

* Time consuming
* Repetitive
* Error-prone
* Doesn't scale

---

## Automated Execution

The workflow performs everything automatically.

Benefits:

* Saves time
* Eliminates repetitive work
* Reduces human error
* Standardizes business processes
* Easily scalable

Instead of repeating work, you simply trigger the workflow.

---

# What is n8n?

**n8n** is an open-source workflow automation platform that allows you to connect applications, APIs, AI models, databases, and custom code together using visual workflows.

The name **n8n** comes from **Nodemation**:

```
Nodemation

N + 8 letters + N

↓

n8n
```

Similar abbreviations:

```
Kubernetes → K8s
```

---

# What Makes n8n Special?

Unlike traditional automation platforms, n8n combines automation with programming flexibility.

It offers:

* Visual workflow builder
* 500+ integrations
* AI-powered workflows
* Agentic AI support
* API integrations
* Custom JavaScript code execution
* Self-hosted and cloud deployment

This makes it suitable for both beginners and experienced developers.

---

# Types of Workflows

Different problems require different workflow structures.

## 1. Linear Workflow

Tasks execute one after another.

Example:

```
Receive Form
↓

Validate Data
↓

Save Database
↓

Send Email
```

---

## 2. Parallel Workflow

Multiple tasks execute simultaneously.

```
          A
        / | \
       B  C  D
        \ | /
          E
```

Example:

After receiving an order:

* Send Email
* Update CRM
* Notify Slack

All happen together.

---

## 3. Conditional Workflow

The workflow follows different paths depending on conditions.

```
          Payment?
          /      \
       Success   Failed
        |           |
 Ship Order     Notify User
```

Conditional workflows allow automation to make decisions.

---

# Understanding Nodes

Every workflow in n8n is made of **nodes**.

A node performs one task.

Examples:

* Call an API
* Read a spreadsheet
* Send an email
* Execute JavaScript
* Ask an AI model
* Store data

There are two major categories.

---

# Trigger Nodes

A workflow always starts with a trigger node.

Think of it as the **starting point** of your automation.

Without a trigger, the workflow never begins.

Common trigger types:

## Manual Trigger

Starts only when you click **Execute Workflow**.

Useful during development and testing.

---

## Schedule Trigger

Runs automatically at specific times.

Example:

```
Every day at 9 AM
Every Monday
Every hour
```

---

## App/Event Trigger

Starts when an external application sends an event.

Examples:

* New Gmail email
* New GitHub issue
* New Stripe payment

---

## Webhook Trigger

Starts when an HTTP request is received.

Useful when no native integration exists.

---

## Form Submission Trigger

Workflow starts after someone submits your form.

---

## Chat Message Trigger

Useful for AI chatbots.

The user's prompt becomes the workflow input.

---

# Action Nodes

After the trigger comes one or more action nodes.

These perform the actual work.

Examples include:

### AI Nodes

* LLM
* AI Agent
* Embeddings
* Chat Models

---

### Integration Nodes

Interact with external services like:

* Gmail
* Slack
* Google Sheets
* Notion
* Airtable

---

### Data Transformation Nodes

Used for:

* Cleaning data
* Mapping fields
* Formatting values

---

### Flow Control Nodes

Control how data moves through the workflow.

Examples:

* IF
* Switch
* Merge
* Split

---

### Core Nodes

General utility nodes.

Example:

* Code Node
* HTTP Request
* Wait

---

### Human-in-the-loop Nodes

Pause automation until someone approves or provides input.

Useful for business approval workflows.

---

# How Data is Represented in n8n

The most important concept in n8n is that **everything is represented as JSON**.

Example:

```json
{
  "name": "Rahul",
  "age": 30,
  "city_name": "Delhi",
  "friends_list": [
    "Amit",
    "Neha",
    "Vicky"
  ]
}
```

---

# How Data Flows in n8n

Understanding data flow is essential.

Each node receives data from the previous node.

```
Trigger

↓

Node A

↓

Node B

↓

Node C
```

Each node processes the incoming JSON and outputs another JSON object.

Think of it as an assembly line.

```
Raw Data

↓

Clean Data

↓

Processed Data

↓

Final Output
```

Every node can:

* Read incoming JSON
* Modify it
* Add new fields
* Remove fields
* Send it to the next node

---

# Expressions in n8n

Expressions allow one node to access data produced by previous nodes.

Instead of hardcoding values, you dynamically reference workflow data.

For example:

```
Customer Name

↓

Read previous node

↓

Insert into Email
```

Expressions are commonly used for:

* Email subjects
* API parameters
* Database queries
* AI prompts
* File names
* Conditions

Expressions make workflows dynamic and reusable.

---

# Flow Control Nodes

Flow control nodes determine how data moves inside the workflow.

---

## Merge Node

Merge combines multiple incoming branches.

It is a **many-to-one** node.

```
Branch A ----\
              \
               Merge
              /
Branch B ----/
```

Two common operations:

### Append

Simply stacks the incoming items together.

```
Input 1

A
B

Input 2

C
D

↓

Output

A
B
C
D
```

---

### Combine

Performs operations similar to SQL joins by matching records from different inputs.

Useful when combining related datasets.

---

# IF Node

The IF node works exactly like an `if-else` statement.

```
          Condition
          /       \
      True       False
```

Example:

```
Order Amount > 1000

True → Premium Shipping

False → Standard Shipping
```

---

# Switch Node

The Switch node behaves like multiple `if-else-if` conditions.

```
        Country
       /   |    \
     USA India UK
```

Each condition directs the workflow to a different path.

Useful when handling many cases.

---

# Split Node

Split performs the opposite operation of Merge.

Instead of combining data, it separates one input into multiple outputs.

```
Input

A,B,C,D

↓

A

B

C

D
```

Useful for processing items individually.

---

# Edit (Set) Node

The Edit or Set node modifies JSON data.

It can:

* Add new fields
* Remove fields
* Rename fields
* Update values
* Create custom variables

Example:

Input

```json
{
  "name": "Rahul"
}
```

Output

```json
{
  "name": "Rahul",
  "country": "India",
  "status": "Active"
}
```

---

# Installing n8n

There are two ways to use n8n.

---

## Hosted (Cloud)

n8n manages everything for you.

Advantages:

* No installation
* Ready to use
* Easy deployment
* Automatic updates

Disadvantages:

* Paid service
* Usage limits depending on plan

---

## Self-Hosted

Run n8n yourself, typically using Docker.

Advantages:

* Free Community Edition
* Full control over your environment
* Better for learning and customization

Disadvantages:

* More technical setup
* Manual upgrades
* Requires Docker and basic server knowledge

---

# Summary

In this article, we covered the foundations of n8n:

* Understanding workflow automation
* Why automation matters
* Introduction to n8n
* Types of workflows
* Trigger and action nodes
* JSON as the core data format
* How data flows between nodes
* Expressions
* Flow control nodes (Merge, IF, Switch, Split, Edit)
* Hosted vs Self-hosted installation

These concepts form the backbone of every n8n workflow. Before integrating AI agents, APIs, or databases, it's essential to understand how workflows are built and how data moves through them.

---

# What's Next?

Will work on a simple worflow automation using n8n

By the end of the series, you'll be able to design and deploy sophisticated AI-powered automation workflows using n8n.

