---
description: >-
  Choose an approval mode, work in a draft, and recover when AI Assistant
  pauses.
---

# Approvals, Drafts, and Recovery

Use **Permission settings** beside the composer to decide how AI Assistant handles eligible writes. New chats start in **Ask for approval**. The selection is saved for that chat.

## Choose an approval mode

| Mode                 | How it works                                                                                | When to use it                                                                             |
| -------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| **Ask for approval** | Review the proposed write in chat. Confirm to save it or decline it and adjust the request. | Use for important business logic, broad edits, and work you want to inspect before saving. |
| **Approve for me**   | Eligible changes are saved automatically. The outcome appears in the same conversation.     | Use for changes you are comfortable letting the Assistant save as it works.                |

Confirm starting a process plan, deleting resources, publishing a revision, changing revision tags, or adding revision comments even in **Approve for me**.

![The full Assistant panel with both Permission settings options open](../.gitbook/assets/aia-1.28.1-tall-approval-modes.png)

Changing mode affects how the Assistant handles writes. Answer a pending approval explicitly. Each action still requires the corresponding [Space permissions](skills-and-permissions.md).

## Review the proposed change

Check the action, target, destination revision, and any summary in the approval card or chat. You can decline and revise the request. After saving, open the result to inspect exact cells, code, models, or flow branches. If the Assistant ran several operations, check the outcome of each one.

![An example approval asking whether to update a rule](../.gitbook/assets/aia-128-approval-review.jpg)

## Work with and without Space Versioning

### Space Versioning off

The Assistant reads and saves directly in the current Space. Your Space Role and approval mode still govern what can be saved. You can continue a chat in the same Space from **History**.

### Space Versioning on

The Assistant uses the revision selected in the application and starts from the current **Published** revision when no revision is selected. In **Published**, you can read and explain rules, run supported tests, and prepare a process plan. Choose an editable **Draft** to create or edit rules, save generated tests, or generate and import a process. You can prepare a process plan on **Published** and choose the draft before you start the build.

Saving content in a draft makes the changes available in that draft. Requesting revision approval and publishing are separate steps with their own permissions. Publishing requires explicit confirmation in either approval mode. See [Working in a Revision](../space/space-version-control/working-in-a-revision.md) and [Roles and Permissions](../space/space-version-control/roles-and-permissions.md).

### Choose a draft in a versioned Space

If you request a supported write while viewing **Published** or another read-only revision, the Assistant can ask you to choose where to save it.

1. When the Assistant asks **Select a destination for these changes?**, select **Yes** to open the revision picker.

![The chat asks to select a destination for a requested change](../.gitbook/assets/aia-1.28.1-revision-destination.jpg)

_Choose Yes to open the draft picker from the pending action._

2. In **Switch Revision**, choose a revision under **Available Draft Revisions**, then select **Switch to Selected**. If you need a new draft and have the necessary permission, select **Fork Current**.

![Switch Revision with the current Published revision, an available draft, Fork Current, and Switch to Selected](../.gitbook/assets/aia-1.28.1-revision-switch.jpg)

_The picker shows the current revision and the drafts you can select. Revision names in this example come from a test Space._

3. Continue the pending action in the chat. Review the proposed write and confirm it separately when asked.

If your request edits an existing rule, choose a draft that contains the same rule and rule version. You can also open the intended rule in the draft and repeat the request there.

### Continue a chat tied to a revision

A regular switch through the application’s revision picker opens a new chat. To resume an earlier conversation, select its original revision and reopen it from **History**. If the old chat started before Space Versioning was enabled and has no revision context, start a new chat in the revision you want to use.

## Generate and import a process

Both approval modes ask you to confirm with **Start plan** before generation. After generation, **Ask for approval** prompts before import. **Approve for me** imports the eligible result when the approved plan completes. See [Design and Build a Complete Process](ai-assistant-features/design-and-build-a-complete-process.md).

## Read the outcome and resume safely

* If the Assistant asks a clarification, answer in the same chat before continuing the dependent work.
* After a save, read the outcome in chat and open the saved resource to test it. A progress message describes work in flight.
* After a pause or a recoverable error, use **Continue** or **Try again** when offered. For a process, completed steps are retained when the Assistant can resume from its checkpoint.
* If a write is unconfirmed, select **Check Status** when offered or inspect the target rule and history. Check whether it was saved before you repeat the request.
