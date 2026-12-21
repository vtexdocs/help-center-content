---
title: 'Search agents'
createdAt: 2026-12-02T12:00:00.000Z
updatedAt: 2026-12-02T12:00:00.000Z
contentType: tutorial
productTeam: Intelligent Search
slugEN: search-agents
locale: en
---

> ℹ️ **Search agents** are in closed beta, which means we're working to improve them. They're currently available only to selected accounts that use [AI Workspace](https://help.vtex.com/en/docs/tutorials/ai-workspace-overview). If you have any questions, contact [Commercial Support](https://help.vtex.com/en/docs/tracks/commercial-support).

**Search agents** are artificial intelligence agents that help you improve your store's search with [Intelligent Search](https://help.vtex.com/en/docs/tutorials/intelligent-search-overview). They analyze how your customers search, diagnose issues, and recommend how to fix them. You decide which recommendations to apply.

The agents work in two ways:

- **Initiatives:** The agents find search issues on their own and organize what needs to be done.
- **Conversation:** You ask about your store's search and ask for analyses or adjustments.

To get started, go to AI Workspace, the VTEX environment where you work with AI agents. To view initiatives, go to the **Initiatives** tab. To start a conversation, go to the **My Assistant** tab and, in the chat, select the **Search Optimizer Agent**. The agent page consists of a conversation window and suggested questions to start an analysis.

## Prerequisites

To use the agents, you need to meet the requirements below:

- You must have access to [AI Workspace](https://help.vtex.com/en/docs/tutorials/ai-workspace-overview).
- Your store must have [Intelligent Search](https://help.vtex.com/en/docs/tutorials/intelligent-search-overview) active.
- [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow) must be installed in your store and collecting search events. Stores using FastStore, Store Framework, or Legacy CMS Portal don't require configuration. For headless stores and mobile apps, see the installation ([headless](https://developers.vtex.com/docs/guides/installing-activity-flow-in-headless-stores), [mobile](https://developers.vtex.com/docs/guides/installing-activity-flow-in-mobile-apps)) and search event tracking ([headless](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-headless-web-stores), [mobile](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-mobile-apps)) guides.

## Concepts

Work in AI Workspace is organized around three concepts:

- **Initiative:** An issue found in the store search.
- **Task:** Action to solve the issue. An initiative can have several tasks.
- **Assignee:** Who performs each task. Some are solved by the agent itself, and others depend on someone on your team. Nothing changes in your store without your approval.

> ℹ️ Learn more in [AI Workspace and gents - Glossary](https://help.vtex.com/en/docs/tutorials/ai-workspace-glossary).

## Initiatives

Initiatives go through two agents: the first agent finds the issue, and the second discovers the cause and recommends an action.

### Search Monitoring Agent

**Search Monitoring Agent** analyzes store search data weekly and opens an initiative when it finds an issue. At this point, it shows what's happening and which search terms are affected, but it doesn't explain the reason yet.

![Initiative screen in AI Workspace, with diagnosis, key findings, tasks, and activity](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/beta/ai-workspace-e-agentes-beta/agentes-de-busca_1.png)

The initiatives it can open are:

| Initiative                                                     | Description                                                                                                                                                                                                                                                                                   | Frequency |
| :------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------- |
| Zero-result terms                                              | Searches that don't return any products and make up the Zero Results Rate (ZRR). The initiative is opened when the store's ZRR exceeds 8% in the last 28 days. When reviewing zero-result term tasks, keep in mind that some terms may reflect products the store intentionally doesn't sell. | Weekly    |
| Popular searches aren't getting clicks                         | Terms with high search volume and low click-through rate (CTR).                                                                                                                                                                                                                               | Weekly    |
| Buyers are interested in products but don't complete the order | Terms with a good click-through rate (CTR) but low conversion.                                                                                                                                                                                                                                | Weekly    |
| Synonym rules are hurting search results                       | Synonyms that are hurting results or have no practical effect.                                                                                                                                                                                                                                | Monthly   |

> ℹ️ Before including a term in an initiative, the agent checks whether it has a relevant search volume. One-off cases don't show in the initiative.

The agents ask for your confirmation before applying any action. Even after the task is executed, you can open a conversation about the initiative.

### Search Optimizer Agent

**Search Optimizer Agent** analyzes each term in the initiative to find out why the issue occurs, since the same issue can have different causes. For example, a popular search may not be getting clicks because:

- A merchandising rule hides the most relevant product.
- The products that show are inactive in the catalog.
- The products are out of stock.

For each cause, the agent creates a task with the recommended action and the assignee. After your approval, the agent creates or removes synonyms, disables merchandising rules, and creates redirects.

If changing other settings is recommended, the agent explains the cause and recommends an action. Your team is responsible for making catalog, inventory, assortment, shipping, and payment adjustments.

> ℹ️ If you dismiss a task, the agent won't suggest the same action again.

![Task screen in AI Workspace, assigned to the Search Optimizer Agent, with the list of zero-result terms](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/beta/ai-workspace-e-agentes-beta/agentes-de-busca_2.png)

## Chatting with Search Optimizer Agent

In addition to initiatives, you can chat with **Search Optimizer Agent** in AI Workspace to ask questions about the store search, request an analysis, or make adjustments. You can also open the conversation from a task to better understand a recommendation.

![Opening the conversation with Search Optimizer Agent in the AI Workspace chat](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/pt/tutorials/beta/ai-workspace-e-agentes-beta/agentes-de-busca_3.gif)

The agent receives messages in natural language and responds in the same language. The following actions are organized by topic.

> ⚠️ The example prompts shown are for illustration only and aren't the only way to interact with the agent.

### Search diagnostics

| Action                           | Description                                                                                                                                                                                                                        | Instruction example                                                                 |
| :------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------- |
| **Explore a search**             | Runs a query the way the buyer sees it: total results, redirects, active [merchandising rules](https://help.vtex.com/en/docs/tutorials/merchandising-rules), and ranking signals, including by postal code in regionalized stores. | "Show me what the search for 'dress shoes' looks like for postal code 10017."       |
| **Explain a product's position** | Shows why a product is in a given position or doesn't show in a search, considering word matching, semantic search, merchandising rules, inventory, and catalog visibility.                                                        | "Why doesn't product 'Runner Pro Sneakers' show in the search for 'running shoes'?" |
| **Show the filters of a search** | Displays the filters the buyer sees, with the product count per value, and explains why a filter is hidden or missing.                                                                                                             | "Which filters show for the search 'jacket'?"                                       |
| **Compare settings**             | Compares the top results with and without semantic search, redirects, merchandising rules, ranking signals, or keyword matching, without changing the store.                                                                       | "Compare the results for 'dress' with and without semantic search."                 |
| **Diagnose zero-result terms**   | Analyzes zero-result terms individually, explains why they don't return products, and proposes synonyms or redirects for your confirmation. Bulk analysis of zero-result terms is done in initiatives.                             | "Why doesn't the search for 'coat' return any results?"                             |

### Search settings

| Action                                   | Description                                                                                                                                                                                                  | Instruction example                         |
| :--------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------ |
| **Check the store settings**             | Summarizes how search is configured (query matching, ranking signals, semantic search, filters, sorting, autocomplete, and regionalization) and how many synonyms, redirects, and merchandising rules exist. | "How is my store search configured?"        |
| **View settings that apply to a search** | Lists the merchandising rules, redirects, and synonyms that apply to a query or category. It separates what's applied from what's inactive and includes the reason.                                          | "What applies to the search 'sneakers'?"    |
| **List merchandising rules**             | Shows all the store rules or filters them by status: applied now, active with an expired period, scheduled, or deactivated.                                                                                  | "Which merchandising rules are active now?" |

### Synonyms

| Action              | Description                                                                                                                                                                                      | Instruction example                                                                                                                          |
| :------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------- |
| **Create synonyms** | Creates one-way synonyms (a search for A also returns B, but not the other way around) or two-way synonyms (all terms match each other). The agent also suggests synonyms for zero-result terms. | "Create a synonym so that 'sneakers' also returns results for 'athletic footwear'." "Add a two-way synonym between 'notebook' and 'laptop'." |
| **Manage synonyms** | Finds the rules and activates or deactivates them individually, in bulk, or all inactive ones at once. Rules are never deleted through the chat.                                                 | "Deactivate the synonym between 'blazer' and 'suit jacket'."                                                                                 |
| **Export synonyms** | Generates a .csv file with the rules that are active in the store and a temporary download link.                                                                                                 | "Export the store's active synonyms as a CSV."                                                                                               |

> ℹ️ Learn more in [Synonyms](https://help.vtex.com/en/docs/tutorials/synonyms).

### Redirects and merchandising rules

| Action                             | Description                                                                                                                                                                                                                      | Instruction example                                                                 |
| :--------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------- |
| **Create redirects**               | Redirects the buyer to a destination URL when the search matches the configured terms. The agent also suggests [redirects](https://help.vtex.com/en/docs/tutorials/redirects) for terms that would benefit from a specific page. | "Redirect searches for 'Black Friday' to our promotions page."                      |
| **Create merchandising rules**     | Promotes, demotes, inserts, or removes products in the results of a search, a category, or all searches, with an optional period. Before saving, it shows a preview of the top results and asks for your confirmation.           | "Promote products from the 'Summer' category in searches for 'bikini' during July." |
| **Deactivate merchandising rules** | Deactivates existing rules found by name.                                                                                                                                                                                        | "Deactivate the merchandising rule 'Summer sale'."                                  |

> ℹ️ Learn more in [Redirects](https://help.vtex.com/en/docs/tutorials/redirects) and [Merchandising rules](https://help.vtex.com/en/docs/tutorials/merchandising-rules).

### Impact reports

| Action               | Description                                                                                                                                                                                    | Instruction example                                                        |
| :------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------- |
| **Generate reports** | Generates a PDF report about the impact of the agent's actions over a period, comparing each affected term before and after over the same number of days. The download link is temporary.      | "Generate a PDF report on the impact of your actions over the last month." |
| **List reports**     | Lists previously generated reports, including their date and an updated download link.                                                                                                         | "Which impact reports have been generated?"                                |
| **Analyze a report** | Explains the overall result (CTR, zero-result searches, orders, and revenue), the biggest gains and drops per term, and the next steps. Merchandising rules are also included in the analysis. | "Show me the impact of the synonyms we created last week."                 |

> ℹ️ A term is only marked as better or worse with at least 30 searches and a CTR variation of 5 percentage points or more. The report becomes final after 31 days.

### Action history

| Action                           | Description                                                                                                                                                                           | Instruction example                                      |
| :------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------- |
| **Check completed actions**      | Shows the agent's change history (synonyms, redirects, and merchandising rules), including the date, author of each change, and the terms involved, even after the task is completed. | "What did you change in my store in the last few weeks?" |
| **Understand a synonym removal** | Explains why a rule was recommended for removal. Suggestions are grouped by impact, and they protect rules whose products had orders or clicks.                                       | "Which synonyms do you recommend removing and why?"      |

> ℹ️ To check the synonym and redirect change log, go to [Audit](https://help.vtex.com/en/docs/tutorials/audit) in the VTEX Admin. Events can take about an hour to show. Merchandising rules and reports aren't logged in Audit.

### Questions and support

| Action            | Description                                                                           | Instruction example                          |
| :---------------- | :------------------------------------------------------------------------------------ | :------------------------------------------- |
| **Ask questions** | Answers questions and helps solve Intelligent Search issues based on support tickets. | "Why doesn't autocomplete show suggestions?" |

## Agent scope

Consider the following points when using the **Search agents**:

| Topic                        | Limitation                                                                                                                                                                                                                                                 |
| :--------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Data outside search**      | When the cause is in the catalog, inventory, assortment, shipping, or payment, the agent explains it and recommends an action, but it doesn't make the change. It doesn't change catalog data or other areas of the VTEX Admin outside Intelligent Search. |
| **Approval**                 | In initiatives, you approve tasks in AI Workspace. For changes made through the chat, the agent shows what it will do and asks for your confirmation before proceeding.                                                                                    |
| **Changes through the chat** | Creates, activates, and deactivates synonyms and only creates redirects, without editing or deleting existing rules. Synonyms are removed only in initiatives after your approval.                                                                         |
| **Import and export**        | There's no option to bulk import synonyms and redirects with a file. You can only export active synonyms in .csv format through a temporary link.                                                                                                          |
| **Query type**               | Text queries only. The agent doesn't process images or voice.                                                                                                                                                                                              |

## Use cases

Here are some scenarios where the **Search agents** can help:

- **Reduce zero-result terms with synonyms:** When buyers search for terms that differ from the ones in the catalog (for example, "coat" instead of "jacket"), you can ask Search Optimizer Agent to explain why the term returns no results and create a synonym so the search also shows the equivalent products.
- **Reduce ZRR in the store:** Search Monitoring Agent opens an initiative when it finds zero-result searches. Search Optimizer Agent finds the cause for each term and creates tasks with synonyms or redirects for you to review and approve. Then you can ask for an impact report.
- **Prepare seasonal campaigns:** Ask the agent to redirect searches such as "Black Friday" to the promotions page and create merchandising rules to promote products from a category during the campaign period.
- **Understand why a product doesn't show:** Ask the agent to explain a product's position in a search and compare the results with and without semantic search, without changing the store.
- **Track the impact of changes:** Ask the agent for a PDF report of the action results, or check the history of what was changed in the store.

## Validating results

After the Search Optimizer Agent applies a synonym or redirect, you can validate the change by following these steps:

1. In the VTEX Admin, go to **Storefront > Intelligent Search > Synonyms** or **Redirects** and confirm that the configuration is correct.
2. Run a test search in your store for the affected term and check whether the results are returned as expected.
3. Check the **impact report** generated by the agent to confirm ZRR improvement.

> ℹ️ If a change doesn't produce the expected result, ask the agent to undo it and create an alternative configuration.

## Learn more

- [VTEX agents list](https://help.vtex.com/en/docs/tutorials/agents-list)
- [AI Workspace and agents - Overview](https://help.vtex.com/en/docs/tutorials/ai-workspace-overview)
- [AI Workspace - Chat](https://help.vtex.com/en/docs/tutorials/ai-workspace-chat)
- [AI Workspace and agents - Glossary](https://help.vtex.com/en/docs/tutorials/ai-workspace-glossary)
- [Intelligent Search](https://help.vtex.com/en/docs/tutorials/intelligent-search-overview)
- [Synonyms](https://help.vtex.com/en/docs/tutorials/synonyms)
- [Redirects](https://help.vtex.com/en/docs/tutorials/redirects)
- [Merchandising rules](https://help.vtex.com/en/docs/tutorials/merchandising-rules)
- [Audit](https://help.vtex.com/en/docs/tutorials/audit)
