---
title: 'AI Workspace - Tasks'
createdAt: 2026-11-24T12:00:00.000Z
updatedAt: 2026-12-10T12:00:00.000Z
contentType: tutorial
productTeam: AI Workspace
slugEN: ai-workspace-tasks
locale: en
---

> ⚠️ AI Workspace is available only for selected accounts.

In AI Workspace, a **task** is a unit of work within an [initiative](https://help.vtex.com/en/docs/tutorials/ai-workspace-initiatives) and has a specific objective. For example: *Improve the titles of the 500 most visited products*.

Each task has an **assignee** who executes it, which can be a human or an AI agent. The responsible party is chosen by the [**Initiative leader**](https://help.vtex.com/en/docs/tutorials/ai-workspace-glossary#initiative-leader).

Tasks exist only within initiatives and can be created in two ways:

- When an initiative is created.
- By interacting with an AI agent in a [chat](https://help.vtex.com/en/docs/tutorials/ai-workspace-chat).

## Tasks page

The **Tasks** page is accessed via the **Tasks** item in the [navigation menu](https://help.vtex.com/en/docs/tutorials/ai-workspace-navigation-menu) and brings together all tasks in your operation, grouped by status.

![AI Workspace tasks page EN](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/beta/ai-workspace-and-agents-beta/ai-workspace-interface/ai-workspace-tasks.png)

The page has a board that organizes tasks into columns, according to each task's status:

- **Open:** Tasks not started yet.
- **Working:** Tasks in progress.
- **Awaiting action:** Tasks that require interaction to move forward.
- **Completed:** Finished tasks.

The columns contain cards that represent the tasks, each displaying the following details:

- **Title:** Task name.
- **Initiative:** Initiative to which the task belongs.
- **Assignee icon:** Visual identification of the human or AI agent in charge of the task.
- **Status icon:** Visual indication of the current status, present only on tasks with **Working** and **Awaiting action** statuses.

## Task details (canvas)

The [initiative details in the canvas](https://help.vtex.com/en/docs/tutorials/ai-workspace-initiatives#initiative-details-canvas) display a list of all its tasks. When you click a task, its details are displayed in the [**canvas**](https://help.vtex.com/en/docs/tutorials/ai-workspace-glossary#canvas).

![AI Workspace task details in the canvas EN](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/beta/ai-workspace-and-agents-beta/ai-workspace-interface/ai-workspace-task-canvas.png)

The task canvas includes the following sections:

- **Title:** Task name.
- **Header:** General task information:
  - **Assigned to:** The user or AI agent in charge of the task.
  - **Status:** Current state of the task. Status display varies by stage:
    - **Open:** Displays the **Send task** button.
    - **Working:** Displays a loading animation.
    - **Awaiting action:** Displays **🔵 Needs attention**.
    - **Completed:** Displays **✔️ Completed**.
- **Description:** Explanation of what the task does.
- **Scope:** Set of items the task acts on.
- **Manual Process:** Actions that a user must perform in the task. This section doesn't appear in tasks assigned to AI agents.

## Task chat

Every task has a **chat**, where you can interact with AI agents to fetch information and perform actions related to the task. To learn more about how interaction with agents works, see the article [AI Workspace - Chat](https://help.vtex.com/en/docs/tutorials/ai-workspace-chat).

![AI Workspace task chat EN](https://cdn.statically.io/gh/vtexdocs/help-center-content/refs/heads/main/docs/en/tutorials/beta/ai-workspace-and-agents-beta/ai-workspace-interface/ai-workspace-task-chat.png)
