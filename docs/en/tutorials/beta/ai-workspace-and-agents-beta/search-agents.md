---
title: 'Search Agents'
createdAt: 2026-12-02T12:00:00.000Z
updatedAt: 2026-12-02T12:00:00.000Z
contentType: tutorial
productTeam: Intelligent Search
slugEN: search-agents
locale: en
---

> ℹ️ The **Search Agents** are currently in closed beta, which means we're working on improving them. Availability is currently limited to selected accounts that use [AI Workspace](https://help.vtex.com/en/docs/tutorials/ai-workspace-overview). If you have any questions, contact [Commercial Support](https://help.vtex.com/en/docs/tracks/commercial-support).

The **Search Agents** are artificial intelligence agents that help you improve your store's search with [Intelligent Search](https://help.vtex.com/en/docs/tutorials/intelligent-search-overview). They analyze how your customers search, diagnose problems, and recommend how to fix them. You decide which recommendations to apply.

The agents work in two ways:

- **Initiatives:** the agents find search problems on their own and organize what needs to be done.
- **Conversation:** you ask about your store's search and request analyses or adjustments.

To get started, go to AI Workspace, VTEX's environment for working with AI agents. To see the initiatives, go to the **Initiatives** tab. To chat, go to the **My Assistant** tab and, in the chat, select the **Search Optimizer Agent**. The agent's page consists of a conversation window and suggested questions to start an analysis.

## Prerequisites

To use the agents, you must meet the requirements below:

- You must have access to [AI Workspace](https://help.vtex.com/en/docs/tutorials/ai-workspace-overview).
- Your store must have [Intelligent Search](https://help.vtex.com/en/docs/tutorials/intelligent-search-overview) active.
- [Activity Flow](https://developers.vtex.com/docs/guides/activity-flow) must be installed in your store and collecting search events. Stores with FastStore, Store Framework, or Legacy CMS Portal don't require configuration. For headless stores and mobile apps, see the installation ([headless](https://developers.vtex.com/docs/guides/installing-activity-flow-in-headless-stores), [mobile](https://developers.vtex.com/docs/guides/installing-activity-flow-in-mobile-apps)) and search event tracking ([headless](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-headless-web-stores), [mobile](https://developers.vtex.com/docs/guides/tracking-search-analytics-events-in-mobile-apps)) guides.

## Concepts

Work in AI Workspace is organized around three concepts:

- **Initiative:** a problem found in your store's search.
- **Task:** what needs to be done to solve the problem. An initiative can have several tasks.
- **Owner:** who executes each task. Some tasks are resolved by the agent itself, and others depend on someone from your team. Nothing changes in your store without your approval.

> ℹ️ Learn more in [AI Workspace and Agents - Glossary](https://help.vtex.com/en/docs/tutorials/ai-workspace-glossary).

## Initiatives

Initiatives go through two agents: the first one finds the problem, and the second one discovers the cause and recommends what to do.

### Search Monitoring Agent

The **Search Monitoring Agent** analyzes your store's search data weekly and opens an initiative when it finds a problem. At that point, it shows what's happening and which search terms are affected, but it doesn't yet explain why.

![Screen of an initiative in AI Workspace, with diagnosis, key findings, tasks, and activity](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/beta/ai-workspace-and-agents-beta/search-agents_1.png)

The initiatives it can open are:

| Initiative | Description | Frequency |
| :---- | :---- | :---- |
| Terms with no results | Searches that return no products and make up the Zero Results Rate (ZRR). The initiative is opened when the store's ZRR exceeds 8% over the last 28 days. When reviewing tasks for terms with no results, consider that some terms may reflect products the store intentionally doesn't sell. | Weekly |
| Popular searches aren't being clicked | Terms with high search volume and low click-through rate (CTR). | Weekly |
| Buyers show interest in products but don't complete the order | Terms with a good click-through rate (CTR) but low conversion. | Weekly |
| Synonym rules are hurting search results | Synonyms that are hurting results or have no practical result. | Monthly |

> ℹ️ Before including a term in an initiative, the agent checks whether it has a relevant search volume. One-off cases don't appear in the initiative.

The agents ask for your confirmation before applying any action. Even after a task is executed, you can still open a conversation about the initiative.

### Search Optimizer Agent

The **Search Optimizer Agent** analyzes each term in the initiative to discover why the problem happens, since the same problem can have different causes. For example, a popular search might not be getting clicks because:

- A merchandising rule hides the most relevant product.
- The products that appear are inactive in the catalog.
- The products are out of stock.

For each cause, the agent creates a task with the recommended action and the owner. After your approval, the agent creates or removes synonyms, disables merchandising rules, and creates redirects.

If other configuration changes are recommended, the agent explains the cause and recommends what to do. Your team is responsible for making adjustments to catalog, inventory, assortment, shipping, and payment.

> ℹ️ If you dismiss a task, the agent won't suggest the same action again.

![Screen of a task in AI Workspace, assigned to the Search Optimizer Agent, with the list of terms with no results](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/beta/ai-workspace-and-agents-beta/search-agents_2.png)

## Chat with the Search Optimizer Agent

Besides the initiatives, you can chat with the **Search Optimizer Agent** in AI Workspace to ask questions about your store's search, request an analysis, or make adjustments. You can also open the conversation from a task to better understand a recommendation.

![Opening a conversation with the Search Optimizer Agent in the AI Workspace chat](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/beta/ai-workspace-and-agents-beta/search-agents_3.gif)

The agent receives messages in natural language and responds in the language of the message. The following actions are organized by topic.

> ⚠️ The instruction examples shown below are for illustration purposes only and aren't the only way to interact with the agent.

### Search diagnosis

| Action | Description | Instruction example |
| :---- | :---- | :---- |
| **Explore a search** | Runs a query as the buyer sees it: total results, redirect, active [merchandising rules](https://help.vtex.com/en/docs/tutorials/merchandising-rules), and ranking signals, including by postal code in regionalized stores. | "Show how the search for 'dress shoes' looks for postal code 01310-100." |
| **Explain a product's position** | Shows why a product is in a certain position or doesn't appear in a search, considering keyword matching, semantic search, merchandising rules, inventory, and catalog visibility. | "Why doesn't the product 'Runner Pro Sneakers' appear in the search for 'running shoes'?" |
| **Show a search's filters** | Displays the filters the buyer receives, with the product count per value, and explains why a filter is hidden or missing. | "What filters appear for the search 'jacket'?" |
| **Compare settings** | Compares the top results with and without semantic search, redirects, merchandising rules, ranking signals, or keyword matching, without changing the store. | "Compare the results for 'dress' with and without semantic search." |
| **Diagnose terms with no results** | Individually analyzes terms with no results, explains why they don't return products, and proposes synonyms or redirects for your confirmation. Batch analysis of terms with no results is done in the initiatives. | "Why doesn't the search for 'coat' return results?" |

### Search configuration

| Action | Description | Instruction example |
| :---- | :---- | :---- |
| **Check store configuration** | Summarizes how search is configured (query matching, ranking signals, semantic search, filters, sorting, autocomplete, and regionalization) and how many synonyms, redirects, and merchandising rules exist. | "How is my store's search configured?" |
| **See what affects a search** | Lists the merchandising rules, redirects, and synonyms that affect a query or category, separating what's applied from what's inactive and stating why. | "What's affecting the search for 'sneakers'?" |
| **List merchandising rules** | Shows all of the store's rules or filters by status: currently applied, active with an expired period, scheduled, or disabled. | "Which merchandising rules are active right now?" |

### Synonyms

| Action | Description | Instruction example |
| :---- | :---- | :---- |
| **Create synonyms** | Creates one-way synonyms (searching for A also returns B, but not the other way around) or two-way synonyms (all terms match each other). The agent also suggests synonyms for terms with no results. | "Create a synonym so that 'sneakers' also returns results for 'athletic shoes'." "Add a two-way synonym between 'notebook' and 'laptop'." |
| **Manage synonyms** | Finds registered rules and enables or disables them individually, in bulk, or all inactive ones at once. Through chat, rules are never deleted. | "Disable the synonym between 'blazer' and 'sport coat'." |
| **Export synonyms** | Generates a .csv file with the store's active rules and a temporary download link. | "Export the store's active synonyms as CSV." |

> ℹ️ Learn more in [Synonyms](https://help.vtex.com/en/docs/tutorials/synonyms).

### Redirects and merchandising rules

| Action | Description | Instruction example |
| :---- | :---- | :---- |
| **Create redirects** | Sends the buyer to a destination URL when the search matches the configured terms. The agent also suggests [redirects](https://help.vtex.com/en/docs/tutorials/redirects) for terms that would benefit from a specific page. | "Redirect searches for 'Black Friday' to our promotions page." |
| **Create merchandising rules** | Promotes, demotes, inserts, or removes products in the results of a search, a category, or all searches, with an optional period. Before saving, it shows a preview of the top results and asks for your confirmation. | "Promote products from the 'Summer' category in searches for 'bikini' during December." |
| **Disable merchandising rules** | Disables existing rules found by name. | "Disable the merchandising rule 'Summer promotion'." |

> ℹ️ Learn more in [Redirects](https://help.vtex.com/en/docs/tutorials/redirects) and [Merchandising rules](https://help.vtex.com/en/docs/tutorials/merchandising-rules).

### Impact reports

| Action | Description | Instruction example |
| :---- | :---- | :---- |
| **Generate reports** | Generates a PDF report of the agent's actions' impact over a period, comparing each affected term before and after, over the same number of days. The download link is temporary. | "Generate a PDF report of your actions' impact over the last month." |
| **List reports** | Lists the reports already generated, with the date and an updated download link. | "Which impact reports have already been generated?" |
| **Analyze a report** | Explains the overall result (CTR, searches with no results, orders, and revenue), the biggest gains and drops by term, and the next steps. Merchandising rules are also included in the measurement. | "Show the impact of the synonyms we created last week." |

> ℹ️ A term is only marked as better or worse with at least 30 searches and a CTR variation of 5 p.p. or more, and the report becomes final after 31 days.

### Action history

| Action | Description | Instruction example |
| :---- | :---- | :---- |
| **Check actions taken** | Shows the agent's change history (synonyms, redirects, and merchandising rules), with the date, who executed it, and the terms involved, even after the task is complete. | "What have you changed in my store over the past few weeks?" |
| **Understand the removal of a synonym** | Explains why a rule was recommended for removal. Suggestions are grouped by impact and protect rules whose products had orders or clicks. | "Which synonyms do you recommend removing, and why?" |

> ℹ️ To check the change log for synonyms and redirects, go to [Audit](https://help.vtex.com/en/docs/tutorials/audit) in the VTEX Admin. Events can take about an hour to appear. Merchandising rules and reports aren't logged in Audit.

### Questions and support

| Action | Description | Instruction example |
| :---- | :---- | :---- |
| **Ask questions** | Answers questions and helps resolve Intelligent Search issues based on support tickets. | "Why isn't autocomplete showing suggestions?" |

## Agent scope

Keep the following points in mind when using the **Search Agents**:

| Topic | Limitation |
| :---- | :---- |
| **Data outside of search** | When the cause is in the catalog, inventory, assortment, shipping, or payment, the agent explains and recommends what to do, but doesn't execute the change. It doesn't change catalog data or other areas of the VTEX Admin outside of Intelligent Search. |
| **Approval** | For initiatives, you approve tasks in AI Workspace. For changes made via chat, the agent shows what it's going to do and asks for your confirmation before executing it. |
| **Changes via chat** | Creates, enables, and disables synonyms, and only creates redirects, without editing or deleting existing rules. Synonym removal only happens through initiatives, after your approval. |
| **Import and export** | There's no bulk import of synonyms and redirects via file. You can only export active synonyms, as .csv, via a temporary link. |
| **Query type** | Text queries only. The agent doesn't process images or voice. |

## Use cases

Here are some scenarios where the **Search Agents** can help:

- **Reducing terms with no results using synonyms:** when buyers search for terms different from the ones in the catalog (for example, "coat" instead of "jacket"), you can ask the Search Optimizer Agent to explain why the term returns no results and create a synonym so the search also shows the equivalent products.
- **Reducing the store's ZRR:** the Search Monitoring Agent opens an initiative when it finds searches with no results, and the Search Optimizer Agent discovers the cause of each term and creates tasks with synonyms or redirects for you to review and approve. Afterward, you can request an impact report.
- **Preparing seasonal campaigns:** ask the agent to redirect searches like "Black Friday" to the promotions page and create merchandising rules to promote products from a category during the campaign period.
- **Understanding why a product doesn't appear:** ask the agent to explain a product's position in a search and compare results with and without semantic search, without changing the store.
- **Tracking the impact of changes:** ask the agent for a PDF report of the results of its actions, or check the history of what was changed in the store.

## Validate the results

After the Search Optimizer Agent applies a synonym or redirect, you can validate the change by following these steps:

1. In the VTEX Admin, go to **Storefront > Intelligent Search > Synonyms** or **Redirects** and confirm that the configuration is correct.
2. Run a test search in your store for the affected term and check whether the results return as expected.
3. Check the **impact report** generated by the agent to confirm the improvement in ZRR.

> ℹ️ If a change doesn't produce the expected result, ask the agent to undo it and create an alternative configuration.

## Learn more

- [VTEX Agents List](https://help.vtex.com/en/docs/tutorials/agents-list)
- [AI Workspace and Agents - Overview](https://help.vtex.com/en/docs/tutorials/ai-workspace-overview)
- [AI Workspace - Chat](https://help.vtex.com/en/docs/tutorials/ai-workspace-chat)
- [AI Workspace and Agents - Glossary](https://help.vtex.com/en/docs/tutorials/ai-workspace-glossary)
- [Intelligent Search](https://help.vtex.com/en/docs/tutorials/intelligent-search-overview)
- [Synonyms](https://help.vtex.com/en/docs/tutorials/synonyms)
- [Redirects](https://help.vtex.com/en/docs/tutorials/redirects)
- [Merchandising rules](https://help.vtex.com/en/docs/tutorials/merchandising-rules)
- [Audit](https://help.vtex.com/en/docs/tutorials/audit)
