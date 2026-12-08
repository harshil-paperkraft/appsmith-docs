---
description: "Use Ask AI in Appsmith to generate, explain and improve your SQL queries and JavaScript modules using natural-language prompts."
toc_min_heading_level: 2
toc_max_heading_level: 4
type: "how-to"
---

---
title: Use Ask AI
description: Use Ask AI in Appsmith to generate, explain and improve your SQL queries and JavaScript modules using natural-language prompts.
type: how-to
---

# Use Ask AI

This guide shows you how to use Ask AI to write queries and JavaScript. Ask AI is an in-editor assistant that uses natural-language prompts to generate, explain and refactor code. It has context about your connected datasources and database schema.

## Before you begin

- Your Appsmith instance must be on v2.0 or later.
- An organization administrator must have **enabled AI Assistant** and configured a provider in **Admin Settings > Organisation > AI Assistant**.
- To use Ask AI for queries, you must have a **datasource connected** to your app.

## Write a query

To generate or improve a SQL query, follow these steps:

1. Open or create a query for your datasource.
2. In the bottom-right corner of the editor, click **Ask AI**, or type `/ask AI`.
3. Enter a natural-language prompt.
   For example, enter "Select name and email from users where status is active", or "Make this query more efficient and add a limit of 100".
4. Review the suggested SQL.
5. Insert or edit the SQL in your query. <!-- TODO(owner): exact label of the button to insert the code -->

<ZoomImage
  src="/img/AskAIQuery.png"
  alt="Ask AI open in a SQL query editor with a natural-language prompt"
  caption=""
/>

<ZoomImage
  src="/img/AskAIExplain.png"
  alt="Ask AI helping with JavaScript in the editor"
  caption=""
/>

:::tip
Connect the datasource and, where possible, select the relevant tables or run a schema discovery step in your environment so Ask AI has up-to-date context for table and column names.
:::

## Write JavaScript

To generate or improve JavaScript logic, follow these steps:

1. Open a JavaScript module or JSObject in your app.
2. In the bottom-right corner of the editor, click **Ask AI**, or type `/ask AI`.
3. Enter a natural-language prompt.
   For example, enter "Return an array of product names from Query1.data", or "Rewrite this to use async/await".
4. Apply the suggested code to your module. <!-- TODO(owner): exact label of the button to apply the code -->

<ZoomImage
  src="/img/AskAIJS.png"
  alt="Ask AI helping with JavaScript in the editor"
  caption="Using AI in JS"
/>

## Verify

<!-- TODO(owner): visible result of applying the AI-generated code -->

If it does not work:

- <!-- TODO(owner): troubleshooting check -->

## Next steps

- [AI Assistant configuration](/getting-started/setup/instance-configuration/ai-assistant): configure your AI provider.
- [Write Code in Appsmith](/write-code/how-to-guides/write-code-in-appsmith): JavaScript, mustache bindings and JSObjects.
- [Connect Data](/connect-data/overview): connect datasources so queries and Ask AI have schema context.
