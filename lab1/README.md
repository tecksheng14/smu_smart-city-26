# Lab 1: Creating AI Agents with watsonx Orchestrate

## Overview

In this lab, you'll learn how to create AI agents using IBM watsonx Orchestrate's out-of-the-box functionalities.

---

## Learning Objectives

By the end of this lab, you will be able to:

- ✅ Navigate the watsonx Orchestrate interface
- ✅ Create and configure AI agents
- ✅ Building a simple RAG agent
- ✅ Deploy agents for use

---

## Setup

### Step 1: Sign up for watsonx Orchestrate trial
   1. **Sign Up**
   - Go to [https://www.ibm.com/products/watsonx-orchestrate](https://www.ibm.com/products/watsonx-orchestrate)
   - Click on **Free 30-day trial**
   - Fill in required information
   - Accept terms and conditions
   - Verify Email

   2. **Provision watsonx Orchestrate**
   - Log in to IBM Cloud [https://cloud.ibm.com](https://cloud.ibm.com)
   - Navigate to **Catalog** > **AI / Machine Learning**
   - Select **"watsonx Orchestrate"**
   - Choose your plan:
     - **Lite/Trial**: Free tier for learning (recommended for workshop)
     - **Standard**: Paid tier with more features
   - Select region (choose closest to your location)
   - Click **"Create"**
   - Wait for provisioning (usually 2-5 minutes)

   3. **Launch watsonx Orchestrate**
   - Once provisioned, click **"Launch watsonx Orchestrate"**
   - You'll be redirected to the watsonx Orchestrate interface

### Step 2: Navigate to Agent Builder

1. Familiarize yourself with the interface:
   - Top Left panel: Navigation and tools
   - Top Right panel: Properties and settings
2. Expand the top left hamburger menu
3. Click on **Build**

<img src="imgs/agent_builder.png">

---

## Create a New Agent

1. Click **"Create agent +"** button
2. Select "Create from Scratch" and give your agent a unique name, e.g. "[Your Initial]_HR Agent"
3. Fill in the description as shown below

```
You are an agent who handles employee HR queries.  You provide short and crisp responses, keeping the output to 200 words or less. You can answer general questions about company benefits.
```
4. Click  **"Create"** to create the agent

<img src="imgs/create_agent.png">

---
## Uploading documents to create a simple RAG agent
1. Scroll down to the **Knowledge** section and click on **"Add Source +"**
<img src="imgs/add_source.png">

2. Click on **"New Knowledge"** when prompted via a modal
<img src="imgs/new_knowledge.png">

3. Select **"Upload Files"** and click **Next**
<img src="imgs/upload_files.png">

4. Upload **"Employee-Benefits.pdf"** found in the sample_data folder and click next
5. Fill up the name and description, as shown below and click on **"Save"**
```
This knowledge base addresses the company's employee benefits, including parental leaves, pet policy, flexible work arrangements, and student loan repayment.
```
<img src="imgs/knowledge_description.png">

---
## Agent behaviour
1. Double check that the document is successfully uploaded (it should appear under knowledge section)
2. Scroll down to the behavior section and insert the instructions below into the Instructions field
```
Use your knowledge base to answer general questions about employee benefits. Answer casually and be casual in the conversation to make the user feel at ease
```
<img src="imgs/behavior.png">

---
## Testing your agent
1. Test your agents with the preview chat on the right. Sample questions are provided below.
```
what can you do for me?
what is the policy on flexible work
```

<img src="imgs/Preview.png">

