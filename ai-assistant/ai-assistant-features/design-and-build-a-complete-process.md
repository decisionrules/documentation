---
description: Design and Build a Complete Process with AI
---

# Design and Build a Complete Process

The steps below show DecisionRules **1.28.1** with AI Engine **1.5.0**. See the [compatibility matrix](../../decisionrules-applications/applications-compability-matrix.md) for other versions.

Process Architect turns a business requirement into a reviewed set of DecisionRules resources. It can plan and generate Decision Tables, Lookup Tables, Scripting Rules, optional subflows, and the main Decision Flow that connects them.

**Availability:** Rules List

The generated process is delivered as a folder containing rules and Decision Flows. A process is not a separate rule type.

## When to Use Process Architect

Use Process Architect when the business outcome requires multiple rule resources and their orchestration.

Use a specialized architect instead when the required result is only:

* One Decision Table
* One Scripting Rule
* One Lookup Table
* One Decision Flow, especially over rules that already exist

## Describe the Process

Open AI Assistant from the **Rules List** and describe the complete outcome. You can also select **Plan Process** from [Skills](../skills-and-permissions.md).

Include:

* The input received by the process
* The final output it should return
* The business decisions and reference data involved
* Required calculations, thresholds, and mappings
* The expected order and dependencies between decisions
* Branches, loops, and failure or fallback behavior
* Existing rules that may be reused
* Important examples and edge cases

The screenshots use a small example you can try.

> Plan a Parcel Dispatch process. Accept `weightKg` and return `route`. Use a Decision Table to classify parcels as `Standard` up to 2 kg or `Heavy` above 2 kg, and a Decision Flow to call the table and return the route.

### Prompt Example

> Build a small-business loan decision process.
>
> The process receives applicant details, company age, annual revenue, requested amount, and credit score. Create separate decisions for basic eligibility, fraud risk, and pricing. Use a Lookup Table for the base interest rate by risk grade. The final Decision Flow must stop on an ineligible or high-fraud-risk application and otherwise return `decision`, `riskGrade`, `interestRate`, and `reason`.
>
> Reuse a compatible existing rule if one is found, but let me review the exact version before using it.

If a core policy is missing, Process Architect asks a clarification question before proposing or continuing the plan.

## Review the Plan

The Assistant proposes an ordered plan before it builds the rules. Open each step to read its responsibility, inputs, outputs, and dependencies. Use **Edit plan** to change editable descriptions, instructions, or input and output fields. Select **Save** to return to the updated plan in chat. For a structural change, such as adding a separate decision or reusing a different rule, explain what you want in chat and review the resulting plan.

![Parcel Dispatch process plan in chat with its decision table and flow steps expanded](../../.gitbook/assets/aia-1.28.1-full-process-plan.png)

_Expand the planned rules to see their steps, then use Edit plan to adjust the plan or Start plan to confirm it._

![Process Architect plan editor with steps and instructions](../../.gitbook/assets/aia-128-process-plan-editor.jpg)

Check the policy and handoffs in the updated plan. Both approval modes require **Start plan** before generation.

## Reuse an Existing Rule

Tell the Assistant which rule you want to reuse and which responsibility it should cover. Give the exact alias and version if you know them. Review the identity and public Input and Output Models in the plan before confirming. The Assistant checks that the reference still matches when generation starts.

## Generate the Process

Select **Start plan** to confirm the reviewed plan. If Space Versioning is on, you can prepare the plan on **Published** and must select an editable draft before the build starts. The build and import use that draft.

Follow activity in the chat. The Assistant builds the rules and flows according to their dependencies. If it needs a business decision, it pauses the relevant step and asks a question in the conversation.

### Answer a Clarification During Generation

Answer the question in chat and select **Continue generation** if shown. Completed steps are retained and the dependent work uses your answer.

![A process pauses to ask for the maximum discount percentage and offers Continue generation](../../.gitbook/assets/aia-1.28.1-process-clarification.jpg)

_In this separate example, enter the missing business value and select Continue generation._

### Retry a Failed Step

If the Assistant offers **Try again** or **Continue**, use the existing chat and draft to resume from a checkpoint when one is available. Check the outcome of any earlier write before starting again.

### Review a Split or Repair

For a complex or invalid step, Process Architect may offer a focused plan adjustment or repair. Review what will change before confirming. If the change affects an already completed dependency, you may need to revise and rebuild the plan.

## Import the Completed Process

After generation, the Assistant has a folder of generated rules and Decision Flows ready to save.

| Mode                 | What happens after generation                                                               |
| -------------------- | ------------------------------------------------------------------------------------------- |
| **Ask for approval** | Review and confirm importing the completed folder in the chat.                              |
| **Approve for me**   | After the approved plan completes, the Assistant imports the eligible result automatically. |

Check the import outcome in the conversation. If the import fails, use the offered recovery action. It can reuse completed generation work. If the save result is unconfirmed, check the destination before trying again.

Open the saved folder and test the process, including the reused rule versions, mappings, fallback branches, and public inputs and outputs. See [approvals, drafts, and recovery](../approvals-drafts-and-recovery.md).

![Ask for approval prompts before creating the Parcel Dispatch process](../../.gitbook/assets/aia-1.28.1-full-process-import.png)

_In Ask for approval, select Yes to import the completed process._

![Changes saved receipt with links to the imported classification table and Parcel Dispatch flow](../../.gitbook/assets/aia-1.28.1-tall-process-result.png)

_The chat confirms the save. Select an imported rule to open and test it._

## Stop or Discard Work

You can stop an active generation or discard a plan that has not been imported. Stopping or discarding proposal work does not delete existing reusable rules and does not import generated resources.

Only one unfinished process can be actively reviewed or generated in the current AI Assistant context. Finish, edit, or discard it before starting another process.

## Tips for Better Results

* Describe business responsibilities, not a preferred technical split, unless that split is a requirement.
* State thresholds, formulas, mappings, and fallback behavior explicitly.
* Keep Decision Tables as the default for declarative business policy.
* Request scripting only when the behavior needs a concrete procedural capability.
* Review every existing-rule reuse selection before generation.
* Treat generation and import as separate approval points.
