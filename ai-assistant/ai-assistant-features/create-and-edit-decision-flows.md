---
description: Create and Edit Decision Flows with AI
---

# Create and Edit Decision Flows

The steps below show DecisionRules **1.28.1** with AI Engine **1.5.0**. See the [compatibility matrix](../../decisionrules-applications/applications-compability-matrix.md) for other versions.

Decision Flow Architect creates and updates visual workflows from natural-language instructions. It can orchestrate existing DecisionRules resources together with branches, iterations, data transformations, variables, configuration values, and other supported Decision Flow nodes.

| Task                   | Availability         |
| ---------------------- | -------------------- |
| Create a Decision Flow | Rules List           |
| Edit a Decision Flow   | Decision Flow Detail |

## Decision Flow or Process Architect?

Use **Decision Flow Architect** when the result should be one Decision Flow, especially when the rules it needs to orchestrate already exist.

Use [Process Architect](design-and-build-a-complete-process.md) when the request requires several new or reused rules plus the Decision Flows that connect them. Process Architect plans and generates the complete set of resources together.

## Create a Decision Flow

Open AI Assistant from the **Rules List** and describe the flow. You can also use **Generate Decision Flow** from [Skills](../skills-and-permissions.md).

### What to Include in Your Prompt

Describe:

* The outcome of the flow
* The public inputs received by the flow
* The public outputs returned by the flow
* The sequence of business decisions and transformations
* Existing rules that should be called, preferably by name or alias
* Branch conditions and fallback paths
* Arrays that should be iterated, collected, merged, or combined
* Values that should remain configurable after generation
* Any external HTTP request and its expected data

Be explicit about formulas, mappings, branch conditions, and required output fields. The Assistant asks a clarification question when a flow-shaping choice cannot be inferred safely.

### Self-Contained Example

> Create a Decision Flow named Application Routing.
>
> Its only public input is `application.score`, a Number. Its only public output is `decision.route`, a String.
>
> Add an editable global configuration value named `highTouchThreshold` with a default of `80`. Start with one branch that compares `application.score` with this value. When the score is greater than or equal to `highTouchThreshold`, assign `HIGH_TOUCH` to `decision.route`. In the default branch, assign `STANDARD` to `decision.route`. End both branches after assigning the output.
>
> Do not call any existing rules or external services.

### Using Existing Rules

When the flow contains business-rule nodes, the Assistant inspects the selected space and binds them to existing resources by rule alias. It uses the bound rule's Input and Output Models when preparing mappings and downstream references.

If the requested rule is missing or several candidates could satisfy the same purpose, clarify which exact rule should be used. Decision Flow Architect creates the flow itself; it does not create a missing child rule as part of the same request.

{% hint style="info" %}
The example on this page uses only flow-native nodes so it can be followed in any space. Decision Flow Architect can also orchestrate existing rules, but a reusable example would depend on rules and Input and Output Models specific to the reader's space. For that workflow, include the exact rule alias and version in the prompt and describe how the flow inputs and prior node outputs map to the rule's saved Input Model.
{% endhint %}

### Review the Proposal

Review the target and any summary in chat. You can decline it and specify a different value or binding.

With **Ask for approval**, review the proposed write in chat and confirm it before saving. With **Approve for me**, eligible changes are saved automatically. In a versioned Space, choose an editable draft when prompted. Read the outcome in chat to see what was saved. Open the saved Decision Flow and test mappings, branches, iterations, and outputs before publishing. See [approvals, drafts, and recovery](../approvals-drafts-and-recovery.md).

> Create a self-contained Decision Flow called Parcel Routing Example. Use `weightKg` as the input and `route` as the output. Assign `Standard` up to and including 2 kg and `Heavy` above 2 kg.

![AI Assistant asks for permission to create a self-contained Decision Flow for parcel routing](../../.gitbook/assets/aia-1.28.1-flow-request.jpg)

_Review and approve creating the flow in chat. Then open the saved result and check the branches in Designer._

## Edit an Existing Decision Flow

Open the Decision Flow and describe the requested change in AI Assistant. It can use the current flow to prepare a targeted edit.

### Editing Examples

> Add a branch that sends applications with `fraudRisk = "High"` directly to manual review.

> Rebind the `Eligibility` node to rule alias `loan-eligibility-v2`.

> Rename the `Calculate price` node to `Calculate premium` and preserve its mappings.

> Add `manualReviewReason` to the Output Model and map it from the review branch.

> Remove the obsolete HTTP request and connect the validation node directly to the pricing node.

### Supported Changes

The Assistant can prepare changes to:

* Workflow nodes and their configuration
* Connections and branch cases
* Existing-rule bindings
* The Input Model
* The Output Model

It prefers targeted changes for a localized request so unrelated nodes remain unchanged. A broad request can produce a wider workflow update.

The flow's identity, alias, version, and other unchanged settings are preserved.

### Review and save a change

Review the action and target version in chat. In a versioned Space, choose an editable draft when prompted. If the proposal needs changes, decline it and refine the request.

After saving, open the flow in **Designer**. Verify the affected aliases, versions, mappings, branches, and public models. In **Test Bench**, exercise the modified path and one path that should stay the same. For example, after changing the cutoff to 3 kg, check that 3 kg returns `Standard` and 4 kg returns `Heavy`.

![Decision Flow canvas showing both branches with a proposed cutoff update waiting for approval in chat](../../.gitbook/assets/aia-1.28.1-flow-edit.jpg)

_Review the proposed branch change in chat while keeping the flow open in Designer._

## Generate Test Input

Open the flow and select **Generate Rule Inputs** in **Skills**. Ask for input that follows the public Input Model and exercises a specific branch or boundary. Review the example, copy it into **Test Bench**, and select **Run**. If the flow calls a service, use an input and environment suitable for testing that dependency.

For a failed completed Test Run, see [Investigate a failed test run](./#investigate-a-failed-test-run).

## Troubleshooting

If the Assistant cannot create or edit the flow:

* Name the exact existing rules that should be bound.
* Specify missing branch conditions, formulas, and public outputs.
* Answer any pending clarification question.
* Use Process Architect if child rules also need to be created.
* Confirm that referenced rules still exist with the expected Input and Output Models.
* Confirm that your role can use AI Assistant and edit the Decision Flow.
* Confirm that the flow is not locked.
