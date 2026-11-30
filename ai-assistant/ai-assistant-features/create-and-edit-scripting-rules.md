---
description: Create and update Scripting Rules with AI
---

# Create and Edit Scripting Rules

The steps below show DecisionRules **1.28.1** with AI Engine **1.5.0**. See the [compatibility matrix](../../decisionrules-applications/applications-compability-matrix.md) for other versions.

Scripting Rule Architect creates new Scripting Rules and prepares changes to existing ones from natural-language instructions.

| Task                    | Availability          |
| ----------------------- | --------------------- |
| Create a Scripting Rule | Rules List            |
| Edit a Scripting Rule   | Scripting Rule Detail |

From Scripting Rule Detail, the Assistant uses the currently open rule and can update its script, Input Model, Output Model, or Rule Variables.

## When to Use a Scripting Rule

Use a Decision Table as the default for business logic that can be expressed as reviewable conditions and outcomes.

Choose a Scripting Rule when the requirement needs procedural behavior that cannot be represented clearly with declarative rules, such as specialized iteration, imperative transformations, or calling an external service from code.

Do not choose scripting only because the request is large or contains a calculation. A formula or an array can often still be represented by a Decision Table or Decision Flow.

## Create a Scripting Rule

Open AI Assistant on the **Rules List** and ask for a Scripting Rule. You can also select the corresponding Skill from [Skills](../skills-and-permissions.md).

Describe:

* **Purpose** – what the rule should do
* **Input properties** – the data received by the rule
* **Output properties** – the values returned by the rule
* **Expected behavior** – transformations, calculations, validation, and branching
* **Edge cases** – missing values, invalid inputs, limits, and error behavior
* **Dependencies** – any existing rules or external services the script must call

If the script uses another DecisionRules rule, provide its name or alias when possible. The Assistant can inspect the space's rule structure and generate references based on existing rules.

The Assistant may ask a clarification question about a missing business decision before generating the rule.

With **Ask for approval**, review the proposed write in chat and confirm it before saving. With **Approve for me**, eligible changes are saved automatically. In a versioned Space, choose an editable draft when prompted. Read the outcome in chat to see what was saved. Inspect the saved script and its public Input and Output Models before relying on the rule.

> Create a Scripting Rule that returns a `surcharge` of 0 for `weightKg` up to 2 kg and 5 above 2 kg. Call it Parcel Surcharge Example.

![AI Assistant proposes creating a Scripting Rule that calculates a parcel surcharge](../../.gitbook/assets/aia-1.28.1-scripting-request.jpg)

_Review the proposed Scripting Rule and approve its creation in chat._

### Prompt Examples

**Normalize Product Prices**

> Create a Scripting Rule that normalizes incoming product prices.
>
> The input contains `amount`, `currency`, a `targetCurrency`, and a map of conversion rates. Reject missing or non-positive amounts. Convert the value, round it to two decimal places, and return `normalizedAmount`, `targetCurrency`, and a list of validation warnings.

**Aggregate Order Items**

> Create a Scripting Rule that receives an array of order items with `quantity` and `unitPrice`. Calculate the subtotal, reject negative quantities, apply the supplied tax rate, and return the subtotal, tax, and total.

## Edit an Existing Scripting Rule

Open the Scripting Rule and describe the required change. AI Assistant uses the open rule as context.

For example:

> Return a validation error when `amount` is zero or negative.

> Add a `taxRate` Rule Variable and use it when calculating the final price.

> Add `normalizedPrice` to the Output Model and update the script to calculate it.

> Replace the call to `customer-score` with version 3 and preserve the existing error handling.

The Assistant can prepare changes to:

* The rule script
* The Input Model
* The Output Model
* Rule Variables

The rule identity, alias, version, and unchanged settings are preserved.

### Review and save the change

Check that the approval targets the intended rule version and review any summary in chat. If the request involves another rule, confirm its alias and version. In a versioned Space, choose an editable draft when prompted.

After the save, check the JavaScript, public models, Rule Variables, and any external calls that changed. Use **Test Bench** and **Run** for a normal case and a boundary or failure case. See [Approvals, Drafts, and Recovery](../approvals-drafts-and-recovery.md).

![Scripting Rule editor with the existing JavaScript and a pending approval for the new surcharge](../../.gitbook/assets/aia-1.28.1-scripting-edit.jpg)

_The editor shows the current code while the approval is pending. After a change from 5 to 7, test inputs of 2 kg and 3 kg and check for outputs of 0 and 7._

If a completed Test Run has failures, see [Investigate a failed test run](./#investigate-a-failed-test-run).

## Tips for Better Results

* State the expected result and failure behavior.
* Use exact input, output, Rule Variable, and dependency names when possible.
* Include important edge cases.
* For a targeted update, describe only what should change.
* Request a complete rewrite only when the current implementation should be replaced.
* Check the proposed action in chat and test the saved rule before publishing.
