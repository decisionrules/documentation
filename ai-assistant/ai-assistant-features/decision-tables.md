---
description: Create and update Decision Tables with AI
---

# Create and Edit Decision Tables

The steps below show DecisionRules **1.28.1** with AI Engine **1.5.0**. See the [compatibility matrix](../../decisionrules-applications/applications-compability-matrix.md) for other versions.

Decision Table Architect can create a new Decision Table or prepare targeted changes to a table that is already open.

| Task                    | Availability          |
| ----------------------- | --------------------- |
| Create a Decision Table | Rules List            |
| Edit a Decision Table   | Decision Table Detail |

## Create a Decision Table

Open AI Assistant from the **Rules List** and describe the business decision you want to automate. You can also search [Skills](../skills-and-permissions.md) for **Generate Decision Table**.

The Assistant first identifies the public inputs, outputs, and required decision behavior. It generates and validates the table before preparing the save action.

### What to Include in Your Prompt

For the best result, describe:

* The decision the table should make
* The conditions that affect the decision
* The expected outcomes
* Important input and output properties
* Thresholds, calculations, or mappings that must not be inferred
* Default or fallback behavior
* Relevant examples and edge cases

You do not need to describe the physical column or row structure. The Assistant can propose it when the business requirements are complete.

You can also attach a supported policy, specification, or spreadsheet and explain which content should be represented by the table.

### Clarification Questions

The Assistant may ask about missing business choices, such as a threshold, formula, outcome, or fallback. A clarification can contain selectable options and an optional free-form answer.

Answer the question in the same chat to continue the current request.

### Creation Examples

**Loan Application Evaluation**

> Evaluate a loan application using the applicant's age and credit score.
>
> Decline applicants younger than 21. Decline applications with a credit score below 600. Otherwise, approve the application.
>
> Inputs: `age`, `creditScore`\
> Output: `approvalStatus`

**Fraud Risk Evaluation**

> Assess transaction fraud risk from `paymentMethod`, `amount`, `country`, and `isVerified`.
>
> * Crypto above 5,000 for an unverified customer returns `High`.
> * Card payments from a high-risk country for an unverified customer return `High`.
> * Bank transfers above 10,000 return `Medium`.
> * Verified transactions below 1,000 return `Low`.
> * All remaining transactions return `Low`.
>
> Output: `riskLevel`

### Generation and Requirements Review

The progress shown in AI Assistant can include:

1. Defining inputs, outputs, and decision logic
2. Drafting the Decision Table
3. Reviewing requirements coverage
4. Improving the draft when necessary
5. Validating the table structure
6. Preparing the result for review or saving

The requirements review checks whether the generated table represents the requested business behavior. If the Assistant cannot validate the result, review the explanation and clarify the requested behavior before trying again.

If the request actually requires several rules and their orchestration, the Assistant can recommend [Process Architect](design-and-build-a-complete-process.md). This keeps each business decision reviewable instead of forcing a complete process into one table.

### Review and save the table

With **Ask for approval**, review the proposed write in chat and confirm it before saving. With **Approve for me**, eligible changes are saved automatically. In a versioned Space, choose an editable draft when prompted. Read the outcome in chat to see what was saved. Open the saved table from the result when a link is available. Test the requested outcomes, including boundary and fallback cases, before publishing. See [approvals, drafts, and recovery](../approvals-drafts-and-recovery.md).

> Create a Decision Table named Shipping Class. Use `weightKg` as the input and `shippingClass` as the output. Return `Standard` for 0–2 kg inclusive and `Heavy` above 2 kg.

![AI Assistant proposes creating a shipping-class Decision Table from a weight-based prompt](../../.gitbook/assets/aia-1.28.1-decision-request.jpg)

_With Ask for approval, review the proposed rule type and confirm creation in chat._

## Edit an Existing Decision Table

Open the Decision Table you want to change and describe the update in AI Assistant. The Assistant uses the current table and any selected cells. The approval and save outcome appear in the conversation.

### Editing Examples

> Change the approval threshold from 5,000 to 7,500.

> Add an ELSE row that returns `Manual review`.

> Disable all rows that return `Rejected`.

> Set the selected cells to return `High risk`.

> Add `customer.segment` to the Input Model and add a condition for premium customers.

> Add a Rule Variable named `minimumIncome` with the value `30000` and use it in the relevant conditions.

> Use the current Test Bench input to update the matching row.

### Select Cells for Additional Context

Before entering the prompt, select a cell or range of cells in the Decision Table. The selection is sent as additional context for requests such as:

> Replace 5,000 with 7,500 in the selected cells.

> Apply the same condition to all selected rows.

> Replace the selected outputs with risk categories.

The Assistant can also use the current Test Bench input and output when the request refers to tested values or the row that produced a result.

### Supported Changes

The Assistant can propose changes involving:

* Cell values and function expressions
* Adding, replacing, deleting, enabling, or disabling rows
* Adding, updating, or deleting columns
* Adding, updating, or removing Rule Variables
* Adding or removing Input Model fields
* Adding or removing Output Model fields

Input columns remain before output columns so the result keeps a valid Decision Table structure. You can also request a name or description change expressly.

### Review Proposed Changes

Check the action and the target version in chat before approving. If the proposal no longer matches the rule or instruction, decline it and describe the change again. In a versioned Space, use an editable draft.

After the save, open the Decision Table and check its rows, columns, models, and Rule Variables as applicable. For a cutoff changed to 3 kg, use **Test Bench** and **Run** to check both sides of the boundary, such as 3 kg → `Standard` and 4 kg → `Heavy`. If a save is unconfirmed, see [Approvals, Drafts, and Recovery](../approvals-drafts-and-recovery.md#read-the-outcome-and-resume-safely).

![Decision Table editor with a request to change the weight cutoff and the pending Save changes to this rule card](../../.gitbook/assets/aia-1.28.1-decision-edit.jpg)

_The current table remains open while you review the new cutoff and decide whether to save._

If a completed Test Run has failures, see [Investigate a failed test run](./#investigate-a-failed-test-run) for help reviewing the rule logic or expected outputs.

## Troubleshooting

If the Assistant cannot create or edit the table:

* Make the required business behavior more explicit.
* Include the relevant input and output properties.
* Answer any pending clarification question.
* Use Process Architect when the request needs multiple rules and a flow.
* Confirm that your role can use AI Assistant and edit the Decision Table.
* Confirm that the table is not locked.
