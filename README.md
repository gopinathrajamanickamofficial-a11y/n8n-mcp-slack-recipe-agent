# MCP-Based AI Agent -- Slack Recipe Bot using n8n

## Project description

An Agentic AI automation that accepts natural-language recipe requests, discovers and executes an MCP-enabled n8n workflow, generates recipes using OpenAI, and posts them to Slack.

## What is MCP?

Model Context Protocol (MCP) is an open standard for connecting AI applications to external tools and services. In this project, the n8n instance-level MCP server exposes eligible workflows as discoverable and executable resources. The AI Agent connects through an MCP Client Tool.

## Architecture

``` mermaid
flowchart TD
    U[User chat request] --> A[AI Agent]
    M[OpenAI Chat Model] -.-> A
    S[Simple Memory] -.-> A
    A --> C[MCP Client Tool]
    C --> N[n8n instance-level MCP server]
    N --> W[Webhook POST]
    W --> E[Edit Fields]
    E --> L[Basic LLM Chain]
    O[OpenAI Chat Model] -.-> L
    L --> P[Slack Send a message]
    P --> Q[Slack channel]
```

## Prerequisites

-   n8n instance with instance-level MCP support
-   OpenAI API credentials
-   Slack credentials and access to the destination channel
-   MCP OAuth2 credentials

## Workflow 1 -- Create the MCP-enabled Slack Recipe Bot

1.  Create a workflow named **Slack- Recipe Bot**.
2.  Add a **Webhook** trigger using POST and a path such as `slack-mcp-execution`.
3.  Add **Edit Fields** and map the incoming recipe request and destination channel.
4.  Connect a **Basic LLM Chain** with an OpenAI Chat Model to generate the recipe.
5.  Add **Slack -- Send a message** to deliver the generated recipe.
6.  Publish the workflow and enable its availability in MCP.

### Node configuration

  ----------------------------------------------------------------------------------------------
  Node / field                        Value
  ----------------------------------- ----------------------------------------------------------
  Edit Fields: text                   `{{ $json.body.text }}`

  Edit Fields: channel                Your Slack channel ID (fixed value)

  Basic LLM Chain: prompt             `{{ $json.text }}` (with recipe-generation instructions)

  Slack: Channel (By ID)              `{{ $('Edit Fields').first().json.channel }}`

  Slack: Message Type                 Simple Text

  Slack: Message Text                 `{{ $json.text }}`
  ----------------------------------------------------------------------------------------------

The simplified workflow does not require a Slack Trigger or Filter because requests originate from the MCP AI Agent.

## MCP instance configuration

1.  Open n8n **Settings → Instance-level MCP** and enable MCP access.
2.  Copy the MCP server endpoint displayed in the instance settings.
3.  Make the published Slack Recipe Bot available in MCP.
4.  Configure the MCP client with the endpoint and OAuth2 credentials.

  ---------------------------------------------------------------------------------------------------------------------
  Setting                             Value
  ----------------------------------- ---------------------------------------------------------------------------------
  MCP server                          n8n instance-level MCP server

  Endpoint                            Instance-provided MCP URL (typically `https://<your-n8n-host>/mcp-server/http`)

  Transport                           HTTP Streamable

  Authentication                      MCP OAuth2

  Tools to Include                    All (or restrict to required tools)
  ---------------------------------------------------------------------------------------------------------------------

### MCP tools

  ------------------------------------------------------------------------------------
  Tool                                Purpose
  ----------------------------------- ------------------------------------------------
  `search_workflows`                  Discover available workflows and their IDs

  `get_workflow_details`              Retrieve workflow details and execution schema

  `execute_workflow`                  Initiate the selected workflow
  ------------------------------------------------------------------------------------

Tool availability and settings labels may vary by n8n version.

## Workflow 2 -- Create the MCP AI Agent

1.  Create a separate workflow named **MCP Implementation**.
2.  Connect **When chat message received** to an **AI Agent**.
3.  Attach an **OpenAI Chat Model** for reasoning and tool selection.
4.  Attach **Simple Memory** for conversation context (optional).
5.  Attach an **MCP Client Tool**, rename it **MCP N8N Instance**, and configure it using the settings above.
6.  Add the following system message under the AI Agent options, then save and publish.

### AI Agent system message

``` text
You are an AI assistant that discovers and executes n8n workflows using MCP tools.
Identify the requested workflow, discover its ID using search_workflows,
and retrieve its execution schema using get_workflow_details.
Construct the required inputs and invoke execute_workflow.
For Slack Recipe Bot, use the Webhook trigger and pass the recipe request
inside inputs.webhookData.body.text. The Slack channel is already configured.
Do not ask the user for technical details that can be discovered automatically.
Return the actual execution ID and status. Do not claim Slack delivery
unless it has been confirmed.
```

## How to execute

1.  Open the chat interface of the MCP AI Agent workflow.

2.  Enter a simple natural-language prompt:

    > Execute Slack Recipe Bot and post a Palak Paneer recipe for 4 people to Slack.

3.  The agent discovers the workflow, retrieves its schema and constructs the execution input automatically.

4.  The MCP server initiates the Recipe Bot, which generates the recipe and sends it to Slack.

5.  Check the execution ID in the Recipe Bot's **Executions** tab and verify the message in Slack.

### Example MCP execution payload (for troubleshooting only)

``` json
{
  "workflowId": "YOUR_WORKFLOW_ID",
  "triggerNodeName": "Webhook",
  "inputs": {
    "webhookData": {
      "headers": {},
      "query": {},
      "body": {
        "text": "Give me a Palak Paneer recipe for 4 people"
      }
    }
  }
}
```

The user does not need to enter this JSON or the workflow ID in normal operation. The agent should construct the payload using the discovered schema.

## Technology stack

n8n, MCP, AI Agent, OpenAI LLM, Basic LLM Chain, Simple Memory, Webhook, OAuth2, HTTP Streamable and Slack API.

## Expected outcome and validation

-   **Input:** Natural-language recipe request.
-   **Output:** AI-generated recipe delivered to the configured Slack channel.
-   **Validation:** MCP connectivity and workflow discovery have been confirmed in the demonstrated setup. Final delivery from the latest simplified workflow remains to be verified.
-   A status of `Started` confirms initiation only, not successful completion. Check the target workflow execution and Slack delivery.

## Security

Keep credentials in n8n credential storage, not in Git. Restrict MCP access to necessary workflows and secure the production webhook against unauthorized calls. Verify compatibility with your MCP execution path when configuring webhook authentication.
