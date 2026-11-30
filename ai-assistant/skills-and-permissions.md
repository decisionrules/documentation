---
description: >-
  Choose a Skill and understand how access follows the role in your current
  Space.
---

# Skills and Permissions

Skills are the tasks AI Assistant can help you with. Open **Skills** from the Assistant header and search for what you want to do. You can also describe the task directly in chat.

## Choose a Skill

1. Open the Space where you want to work.
2. Open AI Assistant and select **Skills**.
3. Search for a task, such as **Generate Decision Table**, **Plan Process**, or **Search Documentation**.
4. Select the Skill to add it to the composer, complete your instructions, and send the request.

![The full Skills panel with the catalog filtered by Generate](../.gitbook/assets/aia-1.28.1-tall-skills.png)

To find a Skill from the composer, type `/` and search for its shortcut. For example, type `/documentation` and select **Search Documentation**. You can edit the message before you send it.

Open the relevant rule for tasks that depend on an existing rule or rule version. For example, open a Decision Table before selecting cells or asking the Assistant to edit that table. The [Features overview](ai-assistant-features/) lists where to start each workflow.

In a versioned Space, the selected revision determines which rules and versions the Assistant can use. If a Skill writes content, select a draft that you can edit. See [working with and without Space Versioning](approvals-drafts-and-recovery.md#work-with-and-without-space-versioning).

## How Space permissions apply

**Use AI Assistant** allows you to open the Assistant when your subscription includes it. Skills also require the normal Space permissions for their underlying actions. DecisionRules uses your effective permissions in the current Space to build the catalog, and checks them again before performing an action.

| Example                             | Access needed                                                                                                                                    |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Answer a documentation question     | Access to AI Assistant.                                                                                                                          |
| Read or summarize a rule            | Access to AI Assistant and permission to read that rule.                                                                                         |
| Create or change a rule             | Access to AI Assistant and the corresponding create or edit permission. Versioned Spaces also apply the draft and revision rules for the action. |
| Review or change revisions and tags | The corresponding Space Versioning permissions and the revision state required for that action.                                                  |

The permission to use AI Assistant and the **Approve for me** mode serve different purposes. The first controls access. The second controls when eligible actions can be saved.

If you cannot use a Skill, make sure you are in the right Space and that your Space Role allows the task. For writes in a versioned Space, check that the target is an editable draft. An Organization administrator can review your Space Role under **Organization → Space Roles**.

A connected external AI tool uses [Authoring MCP access scopes](../integrations/sdk-and-libraries/mcp-servers/authoring-mcp-server.md) together with your Space permissions. For approvals within the app, see [Approvals, drafts, and recovery](approvals-drafts-and-recovery.md).
