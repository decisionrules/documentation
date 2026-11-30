# About AI Assistant

AI Assistant helps you find your way around DecisionRules, understand rules, and turn business requirements into rules and workflows. Start with a question, describe a change, or choose a Skill.

## Accessing AI Assistant

Select **AI Assistant** in the application’s upper-right corner. Drag the left edge of the panel to make it wider. In Cloud, the **Free Trial**, **Lite Plan**, and higher plans include AI Assistant. Your Space Role must include **Use AI Assistant**. Organization administrators can manage this permission under **Organization → Space Roles**.

![The full AI Assistant panel with starter suggestions, History, Skills, and the message composer](../.gitbook/assets/aia-1.28.1-tall-assistant.png)

## Start with a prompt or a Skill

Type your own request or select a suggested task to send its starter prompt. To prepare a specific task such as generating a Decision Table or planning a process, select **Skills** in the panel header. A Skill adds an editable entry to the composer so you can supply details before sending.

Skills follow your effective permissions in the current Space. A user who can read rules can use eligible read actions. Creating and editing require the corresponding Space permissions. The Assistant checks those permissions again when an action runs. See [Skills and permissions](skills-and-permissions.md).

## Review Before You Apply

New chats start in **Ask for approval**. Use **Permission settings** beside the composer to change the mode for that chat.

* **Ask for approval** asks you to review and confirm proposed writes in chat.
* **Approve for me** saves eligible actions automatically. Actions such as starting a process plan or publishing a revision still require explicit confirmation. See [all approval and recovery steps](approvals-drafts-and-recovery.md).

Review the action and its target before approving. After the operation, check the outcome in the conversation and use the result link when one is available. Open the saved rule to test the change before publishing it.

With **Space Versioning** off, the Assistant works directly in the current Space. With it on, the Assistant uses the selected revision. You can read rules in **Published** and choose a **Draft** to save changes. The Assistant can prompt you to choose a draft in chat. See [working with and without Space Versioning](approvals-drafts-and-recovery.md#work-with-and-without-space-versioning).

## AI Assistant Chat History

Select **History** to find saved conversations in your current Space. Search by title or choose **Load more** when available. Use **More actions** on a conversation to rename, pin, or delete it. A chat tied to a specific revision can be continued from that revision. If an older chat has no revision context after Space Versioning is turned on, start a new chat.

![The full History panel with its search field, sample chats, and Load more](../.gitbook/assets/aia-1.28.1-history-12-conversations.png)

## Give the Assistant useful context

State the business outcome and include examples or boundary cases. Depending on the task, the Assistant can use your open rule, selected Decision Table cells, Test Bench input, and earlier chat messages. Type `@` and select an accessible rule version to reference it explicitly. If **Upload files** is available in your configuration, you can also attach supporting files.

Save or discard unsaved changes in the rule editor before asking the Assistant to modify that rule. If the Assistant asks a question, answer in the same chat and review the updated plan or action.

Explore [AI Assistant Features](ai-assistant-features/) for examples by rule type. See [Assistant Setup](assistant-setup/) for Cloud and self-hosted configuration.
