---
description: Find the right Skill or AI Assistant workflow for your task.
---

# AI Assistant Features

Use AI Assistant to find answers, write or update rules, and build multi-rule processes. Open **Skills** to search for a specific task, or describe your goal in chat. Available Skills follow your [Space permissions](../skills-and-permissions.md). Use [Approvals, Drafts, and Recovery](../approvals-drafts-and-recovery.md) to choose how changes are saved.

## General Assistance

| Task                | What you can do                                                                                                                                                                             |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Find an answer**  | Ask a product question, or use **Search Documentation** or **Search Academy** for guides and training.                                                                                      |
| **Find a control**  | Ask where something is. The Assistant can highlight one or more matching controls already visible on the current page. If the target is elsewhere, it guides you to the right screen first. |
| **Find a template** | Describe the business problem to get relevant examples. Review the template before using it.                                                                                                |

## Rule and Process Authoring

| Workflow                                                    | Use it when                                                                                             | Where to start                                                  |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| [Decision Tables](decision-tables.md)                       | Your decision uses conditions, thresholds, and outcomes.                                                | Rules List to create, Decision Table Detail to edit.            |
| [Scripting Rules](create-and-edit-scripting-rules.md)       | The rule needs procedural logic or an integration that is clearer in code.                              | Rules List to create, Scripting Rule Detail to edit.            |
| [Lookup Tables](create-lookup-tables.md)                    | A key retrieves fixed reference values such as prices or country codes.                                 | Rules List.                                                     |
| [Decision Flows](create-and-edit-decision-flows.md)         | You need one flow that connects existing rules or performs a sequence of decisions and transformations. | Rules List to create, Decision Flow Detail to edit.             |
| [Process Architect](design-and-build-a-complete-process.md) | You need several new or reused rules together with the flow that connects them.                         | Rules List. Review and edit a plan before confirming the build. |

## Rule Support Features

* **Generate expressions.** Select a Decision Table cell and ask for an expression or an explanation of its current logic.
* **Generate Rule Inputs.** On a Decision Table, Scripting Rule, or Decision Flow, ask for representative or boundary inputs that fit the rule’s public input model. Copy a case into **Test Bench** and select **Run**.
* **Generate a test suite.** On a Decision Table or Scripting Rule, generate a set of test cases. Review the cases and approve import when prompted. DecisionRules computes expected outputs against the selected saved rule version. Run the suite after import.
* **Summarize a rule.** Ask for a plain-language explanation on a Decision Table. Verify important logic in the actual rule.

## Investigate a failed test run

On an eligible completed Test Run for a Decision Table, Scripting Rule, or Decision Flow, select **Fix test run with AI**, or select **Fix with AI** next to an eligible failed suite.

* **Fix rule with AI** proposes a change to rule logic when the saved expected outputs describe the intended behavior.
* **Update expected outputs with AI** uses the current saved rule’s results to update failed expectations. Review the proposed changes when prompted. Cases that ended in execution errors are skipped by this option.

Open the saved rule or suite to check the changes, then rerun the tests.

## Conversation Context

Supply the business rules and examples that matter to the result. Depending on the task, you can use the open rule, selected cells, Test Bench data, an accessible rule version selected with `@`, or attached files if **Upload files** is available. Reply to clarifications in the same thread and read the result before applying a follow-up.

## Connect another AI tool

See [Authoring MCP Server](../../integrations/sdk-and-libraries/mcp-servers/authoring-mcp-server.md) for connection scopes, available tools, and the separate review and persistence workflow.
