# Lab 4: Create a Custom AI Agent Using the Exadata Database Service MCP Server

## Introduction

In this lab, you will use **Agent Builder** in Oracle AI Database Private Agent Factory to create a custom AI agent connected to the MCP Server for Exadata Database Service. You will configure its model and tools, connect the chat components, and test the flow in Playground.

Ask questions about the supplied retail sales data, inspect the returned tool results, and verify the agent's answers. The preconfigured MCP connection provides access to the workshop database through the approved tools.

**Estimated Time:** 10 minutes

### Objectives

In this lab, you will:

- Create a custom AI agent using Agent Builder.
- Connect a custom agent to the managed MCP Server for Exadata Database Service.
- Test grounded responses using natural language.

### Prerequisites

Before starting this lab, verify that the following resources are available:

- Access to the Oracle AI Database Private Agent Factory workshop environment.
- The workshop user credentials provided to you.
- Access to the **PAF-WORKSHOP** language model.
- Access to the preconfigured MCP Server for Exadata Database Service and its sample retail sales dataset.

> **Note:** The database, AI models, network access, IAM configuration, and supporting resources required for this workshop are provided as part of the workshop environment unless otherwise specified.

You will use **Agent Builder** to create a custom AI agent that interacts with Oracle AI Database through the managed MCP Server preconfigured for this workshop.

Model Context Protocol provides a standardized interface through which an AI agent can discover and invoke approved tools. In this workshop, the MCP Server provides the governed connection between Private Agent Factory and Oracle AI Database.

The resulting flow is:

```text
User
  |
  v
Oracle AI Database Private Agent Factory
  |
  v
Custom AI Agent
  |
  v
MCP Tool
  |
  v
Exadata Database Service MCP Server
  |
  v
Oracle AI Database
```

## Task 1: Review the Preconfigured MCP Server

In this task, you will locate and review the MCP Server that has already been configured in Oracle AI Database Private Agent Factory.

1. In the left navigation menu, scroll to **Utilities**.

2. Select **MCP Servers**.

3. Locate **MCP Server for Exadata Database Service**.

4. Check the connection status. If the row shows **disconnected**, click **Test connection** in **Actions** and check the status again.

    ![MCP Servers showing the shared Exadata connection with a connected status and the View icon.](./images/mcp-servers.png)

    If the test still shows **disconnected**, tell your instructor the connection name and status. Continue with the flow setup. Run the retail questions in Task 5 once the connection is available.

    ![Exadata MCP connection showing disconnected beside the two Actions icons.](./images/exadata-connection-check.png)

    > **Important:** The MCP Server has already been configured for you. Do not click **Add MCP server**, modify the configuration, enter credentials, or delete the existing MCP Server.

5. In the **Actions** column, click the **View** icon.

6. Confirm that the MCP Server name in the dialog matches the connection you selected, then close the dialog.

    You have now located and reviewed the preconfigured MCP Server in Private Agent Factory.

## Task 2: Create a Custom Agent Flow

1. Navigate to **Agent Builder**.

    ![agent builder](./images/navigate-agent-builder.png)

2. On the Agent Builder canvas, add the components required for the custom agent workflow.

    Add the **Agent** component

    ![name flow](./images/name-flow.png)

3. Click the **Edit** pencil beside the flow name and enter a name for the flow.

    For example:

    ```text
    <copy>Database MCP Agent</copy>
    ```

    Enter a description.

    For example:

    ```text
    <copy>Custom AI agent that interacts with Oracle AI Database using MCP</copy>
    ```

    ![name flow](./images/name-flow-save.png)

4. Click **Save changes** to create the flow.

## Task 3: Configure the Agent

1. Select the **Agent** component on the canvas.

2. In **Select LLM to use**, choose **PAF-WORKSHOP (openai_compatible)**.

    ![Agent node showing PAF-WORKSHOP in Select LLM to use.](./images/configure-agent.png)

3. In **Custom instructions**, enter the following:

    ```nohighlight
    <copy>You are an enterprise database assistant.

    Use the connected MCP tools whenever information must be retrieved from Oracle AI Database.

    Base database-related answers on information returned by the MCP tools. Do not invent database records, values, or query results.

    Provide clear and concise responses using short bullet points. When appropriate, include the tool or database information used to support the answer.</copy>
    ```

4. In **Agent description**, enter the name of the agent:

    ```nohighlight
    <copy>Exascale Data Assistant</copy>
    ```

5. Leave the **Prompt** field blank.

6. Leave **Temperature** at the workshop default of `0.01`.

## Task 4: Add the MCP Tools

1. Add an **MCP server** component to the workflow. In its **MCP server** list, select **MCP Server for Exadata Database Service**.

    ![Exadata connection and Allowed tools on the MCP server component.](./images/mcp-server-tool.png)

    In **Allowed tools**, select `schema_information` for schema discovery and `sql_run` for read-only queries. Use the equivalent tools if your instructor supplies a different configuration. Leaving this field empty enables all tools exposed by the server.

    > **Note:** Limiting an agent to the tools required for its intended task reduces unnecessary capabilities and helps maintain a governed agent workflow.

2. Connect the **Tools** output of **MCP server** to the Agent's **Tools** input.

3. Add **Chat input** and **Chat output**.

    Connect the **Message** output of **Chat input** to the Agent's **Prompt** input. Connect the Agent's **Message** output to the **Message** input of **Chat output**.

    ![Retail example showing the connected Exadata MCP server, Chat input, PAF-WORKSHOP Agent, and Chat output.](./images/connect-chat.png)

4. Click **Save** to save the custom agent flow.

## Task 5: Test the MCP Connection in Playground

1. With the Exadata MCP Server connected, open the completed workflow in **Playground**.

2. Enter a prompt that asks the agent about its available database capabilities.

    ![chat mcp](./images/mcp-chat.png)

    For example:

    ```text
    <copy>What database tools do you have available?</copy>
    ```

    Submit the prompt.

    ![database tools](./images/database-tools.png)

3. Verify that the agent recognizes the tools exposed through the MCP Server. If Playground reports **tools discovery failed**, use **Test connection** in **MCP Servers** and retry the tool question once. If the error returns, give the connection name and the error to your instructor, even if the connection status shows **connected**.

4. Enter a natural-language question that requires information from the Oracle AI Database.

    > **Note:** Use a question that corresponds to the sample database objects and data provided with the workshop. In this lab, query the supplied retail sales dataset containing transaction, product, channel, regional, sales, margin, and return information.

    For example:

    **Establish the data scope**

    ```text
    <copy>Give me an executive summary of the retail sales data for the full available period. Include the date range, total net sales, total orders, total refunds, and sales by channel.</copy>
    ```

5. Submit the question.

6. Observe the agent execution. If it stays at **Processing**, reopen the conversation in **Chat history** to check for a result. If the message says an application restart interrupted the run, confirm the connection is available before retrying once.

7. Verify that the agent invokes an appropriate MCP tool. Expand the tool output or execution details when available; ask your instructor to show the execution trace if needed. An answer naming a tool alone does not verify that the tool ran successfully.

8. Review the response returned by the agent. Check the snapshot date and the date range supporting each metric. The daily sales table can cover a longer period than the transaction table. A transaction count may count something other than distinct orders, and a partial channel breakdown covers only the dates supported by its source.

    In this example, the agent reported net sales for the full sales period. It flagged distinct orders and refunds as unverified and gave channel figures for the shorter period covered by the transaction table.

    ![Retail summary showing the full sales period and the limits on orders, refunds, and channel coverage.](./images/retail-summary-coverage.jpg)

    Ask more sample questions:

    **Analyze regional performance**

    ```text
    <copy>For the full available period, show total net sales by region. Include order count and each region’s percentage of total net sales. Sort from highest to lowest.</copy>
    ```

    **Analyze sales trends**

    ```text
    <copy>Using the same daily sales table from the executive summary, use the read-only SQL tool to show monthly net sales for the full available period. Label partial months. If the source supports only transaction counts, label them as transaction counts and omit distinct-order totals.</copy>
    ```

    Compare the highest and lowest full months and check the month-over-month changes. The first and last months in the example dataset have partial coverage.

    **Compare sales channels**

    ```text
    <copy>Compare WEB, STORE, and MOBILE for the full available period using total net sales, order count, average order value, gross margin amount, and margin percentage. Sort by net sales.</copy>
    ```

    **Analyze product profitability**

    ```text
    <copy>Using gross margin amount, defined as net sales minus cost, which five products generated the highest total gross margin? Include product name, category, net sales, cost, gross margin, and margin percentage.</copy>
    ```

    **Ask a cross-analysis question**

    ```text
    <copy>Among the five highest-margin products, which channel and region generated the most net sales?</copy>
    ```

    **Identify improvement opportunities**

    ```text
    <copy>Which region has the highest return rate? Calculate return rate as returned transactions divided by total transactions, and include net sales and refund amount.</copy>
    ```

9. Compare the answer with the returned tool data. Check the date ranges, totals, and calculations against the query results. For a missing metric, ask which object and date range the agent checked. Ask your instructor to check the shared connection if the tools fail or the dataset cannot be queried.

    Congratulations! You have now created a custom AI agent that can interact with Oracle AI Database through the managed MCP Server.

    This architecture enables AI applications to use enterprise database capabilities through a standardized MCP interface while database access remains governed independently from the agent.

## Acknowledgements

**Authors**

* Leo Alvarado, Vishal Patil, Product Management, Oracle Database Cloud Services, Multicloud

**Last Updated Date** - September, 2026
