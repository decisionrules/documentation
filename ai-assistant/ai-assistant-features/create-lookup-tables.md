---
description: Create Lookup Tables with AI
---

# Create Lookup Tables

The steps below show DecisionRules **1.28.1** with AI Engine **1.5.0**. See the [compatibility matrix](../../decisionrules-applications/applications-compability-matrix.md) for other versions.

Lookup Table Architect creates a new Lookup Table from written, human-readable instructions on the **Rules List**.

A Lookup Table stores fixed reference data. One primary key identifies each row, and the remaining columns contain values that can be retrieved. Common examples include product catalogs, country information, price references, customer classifications, and configuration values.

Unlike a Decision Table, a Lookup Table does not evaluate conditions or apply if-then policy.

## What to Include in the Prompt

Describe:

* **Purpose** – what the Lookup Table stores or supports
* **Primary key** – the column that uniquely identifies every row
* **Columns** – the values available for each record
* **Rows** – the actual mappings or reference data

You do not need to define Input and Output Model properties. The Assistant prepares the structure required to query the Lookup Table.

Provide authoritative reference values instead of asking the Assistant to invent them. For bulk rows, create the structure and use **Import CSV Data** in the Lookup Table editor. To import an XLSX rule version, use the [Lookup Table import workflow](../../rules/lookup-table/).

## Create a Lookup Table

1. Open **AI Assistant** from the **Rules List**. Select **Generate Lookup Table** under [Skills](../skills-and-permissions.md) or describe the table in chat.
2. Supply the key, columns, and reference rows. For example, ask for a table called Country Delivery Zones with `countryCode` as its key and `zone` as the result. Use the rows CZ → Central, ES → South, and PT → South.
3. Choose an editable draft if prompted. In **Ask for approval**, check the proposed write and confirm it in chat. See [Approvals, Drafts, and Recovery](../approvals-drafts-and-recovery.md).

![AI Assistant asks for permission to create a Lookup Table from country-to-zone mappings](../../.gitbook/assets/aia-1.28.1-lookup-request.jpg)

4. After **Changes saved**, open the table from the result. Verify known keys and values, such as CZ → Central and PT → South.

![Saved Lookup Table with countryCode as the key, zone values, and the Changes saved receipt in chat](../../.gitbook/assets/aia-1.28.1-lookup-result.jpg)

_The saved example uses the same country-to-zone mappings in a table named Delivery Zones._

## Clarification Questions

The Assistant may ask for essential data, such as a primary key or missing reference values. The clarification can present suitable options together with a free-form answer.

The Assistant may ask which field is the primary key, which columns are required, or whether missing mappings should be added before generation continues.

## Prompt Examples

### Country Reference Data

> Create a Lookup Table containing country information. Use `countryCode` as the primary key and include `countryName`, `currency`, and `region`.
>
> * CZ, Czech Republic, CZK, Europe
> * US, United States, USD, North America
> * JP, Japan, JPY, Asia

### Product Pricing

> Create a product pricing Lookup Table. Use `productCode` as the primary key and include `productName`, `category`, and `price`.
>
> * SKU-001, Widget Pro, Electronics, 29.99
> * SKU-002, Gadget Plus, Electronics, 49.99
> * SKU-003, Tool Basic, Hardware, 15.00

## Tips for Better Results

* Identify exactly one primary-key column.
* Ensure every primary-key value is unique and non-empty.
* List all required columns and mappings.
* Use consistent number, date, code, and text formats.
* Attach a supported file when the reference data already exists in a document or spreadsheet.

## Lookup Table or Decision Table?

Use a **Lookup Table** when one key retrieves fixed reference values, such as a currency by country code or a price by product ID.

Use a **Decision Table** when the result depends on conditions or business policy, such as approving an application or selecting a discount.

Read [Lookup Table](../../rules/lookup-table/) for the underlying rule behavior.
