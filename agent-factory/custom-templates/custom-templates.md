# Build an Agent from a Custom Template

## Introduction

Use the **Market sync agent** template to build a portfolio lookup agent in Oracle AI Database Private Agent Factory. You will inspect its flow, change its prompt, verify a cryptocurrency quote from CoinGecko, and check how the flow reports an unavailable stock quote. Publish the tested flow, then explore how an external application can call it.

**Estimated Time:** 20 minutes

### Objectives

By the end of this lab, you will be able to:

- Import and name a flow from the Template Gallery.
- Explain how the chat, prompt, agent, and MCP server nodes work together.
- Customize the prompt and compare the results in Playground.
- Verify tool results and calculations before publishing.
- Locate the endpoint URL and explain API-key access for a published flow.

### Prerequisites

- Access to the workshop Private Agent Factory instance using the credentials provided by your instructor.
- Permission to create, edit, and publish your own custom flows.
- The **PAF-WORKSHOP** model and the supplied CoinGecko MCP connection. The Alpha Vantage MCP endpoint currently denies access for this workshop, so the stock question exercises the unavailable-price path.

## Task 1: Import and name the template

1. In the left navigation menu, open **Template Gallery**. Enter `Market sync` in **Search templates...**.

    ![Editor Template Gallery filtered to the Market sync agent template](images/template-ms.jpg)

2. On the **Market sync agent** card, click **Import flow**. Agent Builder opens with a copy of the template.

3. Click the **Edit** pencil beside the flow name. Enter a name such as `Portfolio Manager - <your-user-id>` and a short description. Click **Save changes**. Use your assigned user ID so your flow is easy to identify in a shared instance.

## Task 2: Inspect the flow and select the workshop model

1. Collapse the application sidebar and the **Components** sidebar to make room for the canvas. Click **fit view** in the canvas controls to see the flow.

    ![Market sync flow in the Editor account with chat nodes, prompt, agent, and two MCP servers; the API-key field is redacted](images/template-ms-imported.jpg)

    The screenshot hides the Alpha Vantage URL because it contains a key. Keep credentials out of your own screenshots and exported workshop files.

2. Follow the connections from **Chat input** to **Prompt**, then to **Agent** and **Chat output**. The two **MCP server** nodes connect to the agent's **Tools** input.

    | Node | Role in this flow |
    | --- | --- |
    | Chat input | Receives the message entered in Playground. |
    | Prompt | Combines instructions with the `{{user_input}}` variable. |
    | Agent | Uses the selected language model and calls tools to answer the request. |
    | MCP server: Alpha Vantage | Supplies tools for stock and other market data. |
    | MCP server: CoinGecko | Supplies tools for cryptocurrency data. |
    | Chat output | Returns the agent's response to the chat. |
    | Sticky notes | Explain the template; they do not execute. |

3. In the **Agent** node, open **Select LLM to use** and select **PAF-WORKSHOP (openai_compatible)**. Confirm the selected model before continuing.

4. Inspect the MCP server nodes and their notes. The template supplies URLs directly in the nodes; the **MCP server** list can remain unselected when an inline URL is configured. Alpha Vantage and CoinGecko do not have to appear on the **MCP Servers** settings page for these inline connections to be used. Keep the supplied connections and credentials. If **PAF-WORKSHOP** or the CoinGecko connection is missing, ask your instructor to check it. Click **Save** in the toolbar if your changes enable it.

## Task 3: Establish a baseline and customize the prompt

1. Click **Playground** and try this stock question:

    ```text
    <copy>
    For a sample portfolio, I have 10 shares of NVDA. Use the stock pricing tool to report the price in USD, its source and timestamp, and the value of the holding.
    </copy>
    ```

2. Note the response format and how it handles an unavailable stock quote. If it gives a price without a matching tool result, record that as a problem to fix in the prompt.

    Use the back arrow at the top of the chat to return to Agent Builder.

3. In the **Prompt** node's **Template** field, find the **EXCEPTION HANDLING** instructions. Replace the instruction that allows estimated values after a tool failure with:

    ```text
    <copy>
    If no pricing tool returns a quote for an asset, report its price and holding value as unavailable and exclude it from the portfolio total. You may use a standard quote or daily close returned by the tool. Label it as such.
    </copy>
    ```

4. Add the following instructions to the template. Keep the existing `User Query: {{user_input}}` text and the `user_input` connection.

    ```text
    <copy>
    ### WORKSHOP RESPONSE FORMAT
    Return a table with Asset, Quantity, Price (USD), Price source, Quote date or timestamp, and Holding value (USD).
    Use only prices returned by the tools. If a price lookup fails, mark the price and holding value as unavailable and exclude that asset from the total.
    Label the total as partial when any lookup fails. Do not invent prices or timestamps.
    When the tool supplies only a trading date, give the date and say the exact timestamp is unavailable.
    Include one brief sentence naming the tools used.
    </copy>
    ```

5. Click **Save prompt** on the node, then **Save** in the toolbar. The prompt controls the response format and failure handling; the MCP connections still supply the pricing tools.

## Task 4: Verify the cryptocurrency quote and stock failure handling

1. Open **Playground** again and click **New chat**. Repeat the stock question from Task 3. Compare its response with your baseline. The new response should use the requested columns. When Alpha Vantage denies access, verify that it marks both the price and holding value as unavailable.

2. Start another **New chat** and test the cryptocurrency path:

    ```text
    <copy>
    For a sample portfolio, I have 0.01 BTC. Use the cryptocurrency pricing tool to report the price in USD, its source and timestamp, and the value of the holding.
    </copy>
    ```

    ![Editor Playground returning the requested six columns for a BTC holding; quote values and timestamps vary.](images/template-ms-crypto.jpg)

3. Review each answer against the returned tool data. Expand tool output or execution details when available; ask the instructor to show the execution trace if the chat does not expose it. An answer naming a tool is not proof that the tool ran successfully.

    - The cryptocurrency lookup should use CoinGecko. The stock lookup should report Alpha Vantage as unavailable when access is denied.
    - Check the asset, currency, returned price, and available timestamp. A standard quote may report only the latest trading date. A price returned by the tool is enough to calculate the holding value at that quoted price.
    - Multiply the returned BTC price by 0.01 to verify its holding value. If Alpha Vantage access has been restored and returns a quote, multiply the NVDA price by 10.
    - A failed lookup should show an unavailable price and holding value. If some lookups succeed, any total must be labeled partial.

4. If CoinGecko fails, check the error with your instructor before retrying.

    The example below shows how an unavailable stock quote appears in the price and holding value columns.

    ![Stock lookup showing unavailable price and holding value and a partial total after a reported Alpha Vantage limit.](images/template-ms-stock-unavailable.jpg)

5. If Playground stays at **Processing**, open **Chat history** and reopen the conversation to check for a result. If the message says an application restart interrupted the run, retry the question once. If Playground stays at **Loading chat** or has no usable message input, reopen your flow from **My Custom Flows** using **Run flow**. Ask the instructor to check ongoing failures. Publish after checking a successful BTC lookup and its calculation and confirming that the NVDA response handles the result correctly.

## Task 5: Publish the verified flow

1. Use the back arrow to return to Agent Builder. If you opened the chat through **Run flow** and return to **My Custom Flows** instead, click **Edit** on your flow. Save any remaining changes.

2. Click **Publish**, review the **Publish Workflow** dialog, and click **Confirm** after completing the verification in Task 4.

3. Open **My Custom Flows**, locate your named flow, and use **Run flow** to open it. Repeat the BTC question and check that the response still follows the saved format.

## Task 6: Explore external access to the published flow

1. In the chat window, open **Integration options** and select **Endpoint URL**. Use its copy button to copy the endpoint for your own published flow.

    ![Editor Integration options showing Endpoint URL and its API-key requirement](images/template-ms-integration.jpg)

2. Review the text below the endpoint. External requests use `POST` and require an API key in the `Authorization: Bearer` header. Publication and authentication are both required for external execution.

3. For an optional external test, use the API key and request example provided by your instructor for your specific flow. Keep the key out of screenshots and workshop files.

4. If no key is provided, finish this task by identifying the endpoint and explaining the publication and authentication requirements. See [Agent Builder: Publish and Chat With Your Agents Outside the Application](https://docs.oracle.com/en/database/oracle/agent-factory/26.7/paias/agent-builder.html) for details.

    You may now **proceed to the next lab**.

## Explore more agents (optional)

Your account also includes additional examples under **My Custom Flows**, **Knowledge Agents**, and **Data Analysis Agents**. These are outside the required HOL exercises. See Lab 1's optional activity for the catalog and a workflow for running, cloning, modifying, and testing them. You can use what you learned here to change a prompt, choose another supplied model or data source, add components, and build your own agent. Start with a focused question, keep a baseline answer, and retest after each change.

For a guided extension, choose **Optional Lab 5: Linux Monitoring** (15 minutes) or **Optional Lab 6: DBA Incident Detective** (20 minutes) from the workshop menu. Choose either when its required resources are available and time permits. These activities use the builder skills from this lab and can be completed independently of Lab 4.

## Acknowledgements

**Authors**

- Database Applied AI Technical Staff
- Allen Hosler, Principal Product Manager, Database Applied AI
- Kumar G. Varun, Lead PM, Oracle Database Applied AI

**Last Updated Date** - October 21, 2026
