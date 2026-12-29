# Sample User Prompts

This document provides sample natural-language prompts
for testing the MCP-Based AI Agent using n8n.

## 1. Workflow Discovery

- List all available MCP-enabled workflows.
- Find the Slack Recipe Bot workflow.
- Show all active workflows in the n8n instance.
- Which workflows are available for MCP execution?

## 2. Workflow Information

- What is the current status of Slack Recipe Bot?
- Retrieve the details of Slack Recipe Bot.
- What triggers are supported by Slack Recipe Bot?
- Is Slack Recipe Bot available for MCP execution?

## 3. Recipe Generation

- Execute Slack Recipe Bot and get me a Palak Paneer
  recipe for 4 people.
- Generate a traditional Tamil Nadu chicken biryani
  recipe and post it to Slack.
- Send me a mushroom biryani recipe for 6 people
  through Slack.
- Generate a South Indian fish curry recipe.
- Post a healthy vegetarian dinner recipe to Slack.
- Generate a traditional Pongal recipe for 5 people.

## 4. Contextual Conversation

User: Generate a chicken biryani recipe for 4 people.

User: Change it to serve 8 people and post it to Slack.

User: Make it less spicy and send the updated recipe.

The AI Agent uses conversation memory to understand
follow-up requests.

## 5. Technical Execution Prompt

The following prompt can be used for troubleshooting:

Use the MCP execute_workflow tool to execute
Slack Recipe Bot. Discover the workflow ID, select
the Webhook trigger and pass the recipe request
inside inputs.webhookData.body.text.

Do not pass a channel parameter.
Return the execution ID and status.

## 6. Expected Execution Flow

1. User submits a natural-language request.
2. AI Agent understands the request.
3. MCP discovers the appropriate workflow.
4. AI Agent retrieves the execution schema.
5. MCP initiates the workflow.
6. OpenAI generates the recipe.
7. Slack receives the generated recipe.
8. AI Agent reports the execution status.

## 7. Sample Response

Workflow: Slack Recipe Bot
Execution ID: 123
Status: Started

Note: Started indicates that workflow execution has
been initiated. Verify completion in n8n Executions
and confirm that the recipe appears in Slack.
