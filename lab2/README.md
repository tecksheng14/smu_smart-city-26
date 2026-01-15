# Lab 2: MCP Server Integration with watsonx Orchestrate

## Overview

In this lab, you'll learn how to extend watsonx Orchestrate capabilities by connecting to Model Context Protocol (MCP) servers and performing inference operations. This enables your agents to leverage external AI models and services.

---

## Learning Objectives

By the end of this lab, you will be able to:

1. ✅ Connect watsonx Orchestrate to MCP servers
2. ✅ Configure authentication and security settings
3. ✅ Send inference requests to MCP servers

---

## What is MCP?

The **Model Context Protocol (MCP)** is an open standard that enables seamless communication between AI applications and external services. It provides:

- **Standardized Communication**: Consistent way to interact with AI models
- **Tool Integration**: Access to external tools and resources
- **Context Management**: Efficient handling of conversation context
- **Extensibility**: Easy integration of new capabilities
---

## Sample MCP server setup

### **Prerequisites**

- Access to internet and email
- IBM watsonx Orchestrate access
- Valid email address for Xero account creation

### **Create Xero Account**

- Navigate to https://www.xero.com
- Click on “Start your free trial” or “Sign up”
- Fill in your details including email, password, and company information
- Complete the account verification process through email

### **Change Country Setting to New Zealand**

- From the Xero dashboard, click on the company name on top left
- Select **"My Xero"** from the dropdown
<img src="imgs/click-my-xero.png">

- In the new tab that opens, click on change country
<img src="imgs/change-country.png">

- Change the country to **New Zealand**

---

## Creating Xero App

### **Access Developer Portal**

- Navigate to https://developer.xero.com
- Sign in using your Xero account credentials
- Click on My Apps in the navigation menu

### **Create New App**

- Click on New app button
- Fill in the app details:
  - App name: Enter a descriptive name (e.g., “Finance Agent Integration”)
  - Company or App URL: Add the link to your Xero dashboard screen. An example is shown below
  - Choose Custom conection
- Click Create App

<img src="imgs/fill-app-details.png">

### **Configure App Scopes and authenticate app**

- In the app configuration page, scroll to the Scopes section
- Select the following required 7 scopes
  - ```accounting.transactions```
  - ```accounting.contacts```
  - ```accounting.settings```
  - ```accounting.reports.read```
  - ```payroll.settings```
  - ```payroll.employees```
  - ```payroll.timesheets```
- Click Save and Connect to apply the scope settings, and Authorization Email Sent pop-up will appear at bottom-left of screen

<img src="imgs/scope-auth-mail-sent.png">

- Go to your inbox and find the authentication email from Xero and click on connect

<img src="imgs/open-email-click-connect.png">

- Review the permissions and click Allow Access to authorize the connection

<img src="imgs/allow-access.png">

### **Retrieve Credentials**

- Return to your app page in the Xero Developer Portal. You may have to refresh the Developer Portal page after allowing access
- Navigate to Configuration from the left list
- Generate Secret by clicking on the button
- Note down the following credentials (you’ll need these for watsonx Orchestrate)
  - Client ID: Copy this value
  - Client Secret: Copy this value (click “Show” to reveal)

<img src="imgs/xero-creds.png">

---

## Setting up Connection in watsonx Orchestrate

### **Access watsonx Orchestrate**

- Log into your IBM watsonx Orchestrate instance
- Navigate to the Connections section from the main menu

<img src="imgs/connections-tab.png">

### **Configure Xero Connection in WxO**

- Click on **Add new connection**
- Provide the details for the connection - Unique Connection ID, name and description, and click save and continue. For example, ```xero-connection-mcp-[your initial]```

<img src="imgs/conection-details.png">

- Select **Authentication type** as **Key Value Pair**
- Select **Credential type** as **Team Credentials**

<img src="imgs/draft-env-kv-pair-team.png">

- Provide the required values in the key-value as ```XERO_CLIENT_ID``` and ```XERO_CLIENT_SECRET``` that you got earlier, click **Connect** followed by **Next** 

<img src="imgs/provide-values-click-connect.png">

### **Configuration for Live Envrionment**

- Repeat the configure Xero Connection process for the **Live** environment. The one you did earlier was for **Draft** environment. 
- Click on **Add connection** once done

<img src="imgs/repeat-for-live-env.png">

---

## Creating Agent with Xero MCP Server

### **Create New Agent**

- Navigate to Agent Builder in watsonx Orchestrate
- Click on Create agent
- Select ‘Create from scratch’, and add agent details
  - Give your agent a unique name 
  
  ```[Your Initial]_Xero_Finance_Agent```

  - Add description

  ```This agent provides comprehensive finance management capabilities through Xero integration, including invoice management, contact management, and financial reporting.```

- Click on Create

### **Add Xero MCP Server**

- Scroll to the Toolset section, click on **Add tool**
- Under **Add from**, select **MCP server** option

<img src="imgs/add-mcp.png">

- Click on **Add MCP server**

<img src="imgs/add-mcp-server.png">

- Select **Local MCP server** and click **Next**

<img src="imgs/local-mcp.png">

- Fill in the MCP server details 
  - Unique Server name. For example: ```xero-mcp-server-workshop-[your initial]```
  - Description
- From Select Connection dropdown, choose the connection you created earlier
- Enter the following Install command

  ```npx -y @xeroapi/xero-mcp-server@latest```

- Click Connect, and then done

<img src="imgs/local-mcp-2.png">

- Once done, you should be seeing a screen listing all the available tools (see below)

<img src="imgs/tools-mcp.png">

- Search for **"list-invoices"** and **"list-contacts"** and click on the checkbox for both tools

<img src="imgs/select-tools.png">

- Finally, Click on **Add to agent**
- The tools should be displayed in the **Toolset** section

<img src="imgs/tools-added.png">

---

## Testing your agent

- Scroll down to the Behavior section. Insert the instructions below into the Instructions field

```
when user asks invoices for a specific contact, get the contact id from list contacts before running list invoices tool one by one for each page.
when asked about pending invoices, iterate over all pages of list invoices tool and find the pending invoices from the whole list. Do not ask for user input. Provide all invoice information such as contact, amount paid or due and due date. Format the answer nicely.
Pending account receivables are those where Type is ACCREC and Status is AUTHORIZED
```

<img src="imgs/mcp-behavior.png">

- Test your agent in the preview chat on the right side (sample questions can be found below)

```
which invoices are pending for Boom FM?

what are the pending invoices?

List 5 invoices
```

<img src="imgs/example-1.png">
<img src="imgs/example-2.png">

---

## Additional resources/readings

- [Top five Reasons why to use watsonx Orchestrate Agents](https://heidloff.net/article/five-reasons-why-watsonx-orchestrate/)
- [Connecting to MCP tools with watsonx Orchestrate](https://developer.ibm.com/tutorials/connect-mcp-tools-watsonx-orchestrate-adk/)
- [Converting SSE to STDIO via the MCP Gateway](https://heidloff.net/article/mcp-gateway/)

---