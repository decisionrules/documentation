---
description: DecisionRules on-premise / private cloud release notes
cover: >-
  https://images.unsplash.com/photo-1494961104209-3c223057bd26?crop=entropy&cs=tinysrgb&fm=jpg&ixid=MnwxOTcwMjR8MHwxfHNlYXJjaHwyfHxjb250YWluZXJ8ZW58MHx8fHwxNjU1ODE3OTYz&ixlib=rb-1.2.1&q=80
coverY: -886.6495601173019
---

# On-Premise / Private Cloud

Here you can find the release notes for the on-premise & private cloud versions of DecisionRules.

## On-Premise / Private Cloud

### Version 1.28.2 - 12/2026

* DecisionRules Server now supports **MongoDB 9.0** and raises the minimum supported MongoDB version to **4.4**. See [Database prerequisites](../../other-deployment-options/docker-and-on-premise/prerequisites.md#database) for supported database versions.
* Minor Bug Fixes

### Version 1.28.1 - 12/2026

* **AI Assistant Skills and rule previews.** Choose a Skill to explain a rule, turn a rate sheet into a lookup table, or draft a decision table. Review additions and removals before applying a change. In versioned spaces, choose the draft you want to edit.
* **Editable process plans.** Review the proposed steps, change their instructions and save the plan. When you are ready, generate the rules and review the proposed import.
* **Fix with AI.** After a failed test, choose whether to revise the rule or update the expected result.
* **MCP tools.** Search a folder and its subfolders, validate a proposed rule, or add a revision comment when your connection has write access.
* **Docker versions.** Use Client and Server `1.28.1.0` together. For AI Assistant features, pair them with AI Engine `1.5.0.0`. Reviewed edits to existing rules in versioned spaces require MongoDB transaction support.
*   **Copying rules between spaces with the Management API**

    `POST /api/rule` now uses `baseId` as the rule’s ID when that field is present. If you copy a rule to another space on the same database and keep the original `baseId`, the API rejects the request because the ID is already in use.

    * **Creating a copy?** Remove both `baseId` and `ruleId` from the exported JSON so the API generates a new ID.
    * **Updating an existing rule?** Use `PUT /api/rule/{identifier}/{version}` with the ID or alias and version of the rule in the destination space.

### Version 1.28.0 - 11/2026

* **Space Versioning** - Change the rules of a space through draft revisions, review and approval, and publish them when they are ready. Compare revisions rule by rule, roll back to an earlier revision, and point integrations at revisions by name with revision tags. Space Versioning is available when your licence includes it; new organization spaces are then versioned from the start. Read the [Space Version Control](../../space/space-version-control/) section.
  * The Solver API keeps answering from the published revision; add `?revisionIdentifier=` to solve against another revision on both the GAIA (v1) and AERO (v2) solvers. **On a versioned space, Management API calls and test-run starts have to name a revision with `?revisionIdentifier=` — update CI/CD pipelines before enabling versioning on the spaces they manage.** See [API and Integrations](../../space/space-version-control/api-and-integrations.md).
  * New **Space Versioning** group of space-role permissions, new **Revisions** webhook events, and revision information in Event Logs, Audit Logs, Jobs and Test Runs.
  * Comparing revisions also shows rules and folders that were moved and folders that changed.
  * Space Versioning requires MongoDB with multi-document transactions: a replica set (a single-node replica set is enough) or Azure Cosmos DB for MongoDB (vCore). It is refused on Azure Cosmos DB for MongoDB (RU). **Convert a standalone MongoDB to a replica set before enabling it.** See [Self-Hosted Requirements](../../space/space-version-control/self-hosted-requirements.md).
* **Recycle Bin** - Rules deleted in a revision can be restored from the new **Space → Recycle Bin** page.
* **Detailed health check** - `/health-check` now returns JSON that reports each required dependency (database, Redis primary and reader, the jobs server where this server runs one, and the AERO solver) plus informational transaction and `API_URL` checks. **An unhealthy server now answers HTTP 503 with a JSON body instead of HTTP 500 with plain text, and the check also fails when this server should run a jobs server that is not running — update monitors and probes that parse the old response.** See [DecisionRules Server](../../decisionrules-applications/server-app.md).
* **MCP access scopes** - When you connect an MCP client, choose what it may do: Management full access, Management read-only, or Solver access. The scope of an existing connection can be changed without reconnecting. The new space-role permissions **MCP Authoring Full Access**, **MCP Authoring Readonly** and **MCP Solver** control which scopes a user can grant. See [Authoring MCP Server](../../integrations/sdk-and-libraries/mcp-servers/authoring-mcp-server.md).
* **Authoring MCP tools renamed** - The MCP tool catalogue was consolidated and renamed, for example `get_latest_rule` and `get_rule_version` became `get_rule` and `create_rule` became `import_rule`. New tools cover folders, test suites, revision tags and rule analysis. **MCP clients must reload the tool list after the upgrade**, and prompts or scripts that call tools by their old names must be updated. See [Authoring MCP Server](../../integrations/sdk-and-libraries/mcp-servers/authoring-mcp-server.md).
* **AI Agent follows the licence** - **Creating, importing, saving, copying or moving an AI Agent rule, and creating a template from one, is refused with HTTP 426 "AI Agent is not enabled." unless the licence enables AI Agent (`aiRules`). A licence without this setting counts as disabled, so check spaces that hold AI Agent rules before upgrading.** See [AI Agent](../../rules/ai-agent/).
* **Docker client under a URL subpath** - The client works when it is served under a URL subpath: fonts, assets, sign-out and copied links stay on that path. See [DecisionRules Client](../../decisionrules-applications/client-app.md).
* **Dependent Lookup Table Reference filtering** - Decision Table columns that take their valid values from a Lookup Table can filter the choices by a value in the same row or by a static value. See [Valid Values](../../rules/decision-table/decision-table-designer/table-operations/valid-values.md).
* **Valid values for calculation columns** - Calculation columns can now have valid values: a list, a regular expression or a Lookup Table Reference. Cells that do not match are highlighted; solving is not affected.
* **Dynamic Business Rule on a Lookup Table** - A Dynamic Business Rule node that resolves to a Lookup Table now follows only its Lookup Method, whatever strategy the node stores, and returns the lookup value in its single `output` field without the Lookup Table's output wrapper. **Flows that mapped the previously wrapped output must be remapped.**
* **`JWT_SECRET` warning** - The server logs a warning at startup when `JWT_SECRET` is not set or still has the built-in default. Set a unique value; changing it later signs out all users. See [Environment Variables](../../other-deployment-options/docker-and-on-premise/containers-environmental-variables.md).
* **Log index rebuild** - On its first start, 1.28.0 drops and rebuilds the Service Logs and Event Logs indexes. On large log collections this start takes longer; no log data is changed.
* **Save conflict warning** - When you save a rule that someone else saved after you opened it, the application asks whether to continue, reload the rule or cancel.
* **Client and server version warning** - The application warns when the client and server versions differ.
* **Clearer folder deletion** - The application explains when a locked rule prevents deleting a folder.
* **Space deletion** - Deleting a space now also removes its rule history and versioning data.
* Minor improvements, bug and UI fixes - refreshing a page opened from Inspect in rule no longer ends in a 404, going back after licence validation no longer reports an invalid licence, the startup `API_URL` check no longer logs false errors while nginx starts, test result comparison respects ignored outputs, the formula bar shows the right value after pasting into BETWEEN cells, the test bench loads the right values after importing a new rule version, audit logs paginate correctly on smaller screens, AI access recovers after a session token refresh, resending a verification email works for accounts without a password, and realtime presence recovers after reopening a rule or a server restart.

### Version 1.27.1 - 10/2026

* **Two-factor authentication (2FA)** - Protect email-and-password sign-ins with a code from an authenticator app. Enable personal 2FA in **Profile → Settings**. See Two-factor authentication.
* **Environment Settings** - Environment Managers can configure environment SSO and allowed email domains directly in **Environment → Settings**. See Environment Settings, including the recommended setup workflows.
* **Users management** - View whether users have a password and 2FA configured, and reset a user's 2FA to help restore access.
* **Session security** - Improved invalidation of existing sessions after password changes, password resets, and changes to 2FA or environment authentication settings.
* **Error response headers** - Error responses no longer include `X-Error-Code` or `X-Overwrite-Error-Code`. **Integrations that rely on these headers need to be updated.**
* **Folder deep links** — Users can copy or open a direct link to a Space or folder and land on the focused folder tree
* **OTLP support for AERO** - The AERO solver now fully supports telemetry and logging as covered in [opentelemetry-and-access-logging.md](../../other-deployment-options/docker-and-on-premise/opentelemetry-and-access-logging.md "mention")
* Minor improvements, bug and UI fixes

### Version 1.27.0 - 10/2026

* **AERO solver engine** - A new rule execution engine providing a major performance improvement over the previous engine, GAIA. AERO can be enabled in space settings for validation before migration. To execute rules with AERO, use the v2 Solver API endpoint (`/rule/v2/solve/`). For more details see [rule-solver-api.md](../../api/rule-solver-api/rule-solver-api.md "mention")
* Minor Bug Fixes

### Version 1.26.2 - 9/2026

* **Expanded AI Assistant authoring** - Create and edit Decision Flows from natural-language requests, turn business requests into reviewed multi-rule processes, reuse compatible existing rules, resolve blockers through focused clarifications, and paste supporting files directly into AI chat.
* **SCIM 2.0 user provisioning** - Configure identity-provider integration and access tokens, automatically provision organization users and groups, and identify SCIM-managed members and teams in the application.
* **Rule test portability** - Export and import rules together with their tests.
* **Improved permissions** - Inspect effective Space permissions, search permission lists, configure roles with clearer descriptions, and **control API key access more precisely by key type**. As part of this change, **Solver API keys are now masked** in audit logs.
* **Decision Table authoring and validation** - Duplicate rows, improved date picker in DATE cells, improved consistency in function parsing and validation. **Management API requests that write Decision Tables with explicitly unsupported operators now return HTTP 406.**
* **Decision Flow** - Arrange flows automatically and use the Function node for calculations, data transformations, and grouped SUM, AVG, MIN, MAX, or MEDIAN operations without creating a separate rule.
* **MongoDB wire-compression support** - the DecisionRules server now supports compression through the connection URI and includes native `zstd` support in the server image; actual compressor support depends on the database service.
* Minor improvements, bug and UI fixes

### Version 1.26.1.1 - 8/2026

* **Date Condition Whitespace Handling** — Resolved a bug where leading whitespace in Date Condition cells caused silent matching failures in the solver. **Note that this fix involves a change in behavior: rows with leading whitespace that previously failed to match will now match correctly.**
* **Decision Table Serialization Fix** — Unified the underlying value serialization (`null` vs `""`) when switching between condition types (ANY, ELSE, EQ). This ensures consistent behavior in the solver regardless of how a cell was edited.
* **Dashboard & Space Permissions** — Fixed "You do not meet permissions for this" errors that occurred for space users with certain missing permissions.
* **Minor Bug Fixes**

### Version 1.26.1 - 8/2026

* **MCP Connections** - Added a [new MCP Connections section](../../space/mcp-connections.md) to Spaces. Manage active MCP connections from a central location.
* **AI Assistant** can now [edit Decision Tables directly](../../ai-assistant/ai-assistant-features/decision-tables.md) and [much more](../../ai-assistant/ai-assistant-features/).
* **New AI Assistant Permission** – A new permission controls access to the AI Assistant.
* **Enhanced Teamwork collaboration -** Gain better visibility into collaborative editing with expanded presence indicators, real-time activity tracking, unsaved change previews, and collaboration support across rule editors. See more details [here](../../rules/common-rule-features/teamwork.md).
* **Quit Solve On Fail** - Added a [new solver option](../../api/rule-solver-api/rule-solver-api-1.md#quit-solve-on-fail) to terminate rule execution when an error occurs instead of continuing evaluation.
* **Date filters in Folders** - filter the folder structure to display rules based on when they were last modified.
* **Search rules by variables** - The rule list can now be searched using full or partial input and output model variable paths.

### Version 1.26.0 - 7/2026

* **Decision Intelligence** - Decision Intelligence turns Audit Log data into visual insights, helping users explore rule evaluations over time through charts, frequency distributions, time series, and raw data tables. Discover Decision Intelligence visiting new [dedicated section](../../intelligence/intelligence-introduction.md).
* **Event Logs** - Event Logs give a clearer overview of what happens in a Space, including rule-related actions in the application and requests made to the Space through the API. Details about improved logs can be found [here](../../space/event-logs-service-logs-and-notifications.md).
  * Webhook Changes - Rule events can now dispatch webhooks. The webhook payload model has been updated to support this extension.
* **Custom Branding** - Organizations can now customize their workspace with a company **logo** and **brand colors** for selected UI elements, including buttons, badges, and other key components. For more information about custom coloring visit [#organization-branding](../../organization/settings.md#organization-branding "mention").
* **Dark Mode** - Users can now switch the application to Dark Mode. How to switch to Dark mode, you can find here: [settings](../../profile/settings/ "mention").
* **Rule Tests Redesign** - Rule tests now have improved design and better UX for test management, running and inspecting.

### Version 1.25.2 - 6/2026

* New AI Assistant features - File import, Lookup Table generation, Space knowledge. [ai-assistant-features](../../ai-assistant/ai-assistant-features/ "mention")
* Native DecisionRules MPC Server - Allows you to connect DecisionRules to your LLM and let it read, manage and solve your rules. [authoring-mcp-server.md](../../integrations/sdk-and-libraries/mcp-servers/authoring-mcp-server.md "mention")
* Revision of permissions - All permissions stay the same, but we have done a wide revision of their effects and fixed a number of bugs or incorrect behaviors of the app. **Note that this revision involves changes in the interpretation of permissions.** [permissions.md](../../organization/resources/space-roles/permissions.md "mention")
* OpenTelemetry support - DecisionRules now provides built-in OpenTelemetry support using the OTLP (OpenTelemetry Protocol) standard, enabling export of traces, logs, and metrics to OTLP-compatible observability platforms such as Grafana, Jaeger, Datadog, OpenTelemetry Collectors, and other enterprise monitoring solutions.
* Custom proxy support for on-premise deployments - Customers can now configure a custom proxy for external API calls from the DecisionRules server, allowing integration with existing enterprise network infrastructure, security policies, and outbound traffic controls.
* One-click rule investigation from Decision Flow logs - Users can now directly open a rule executed within a Business Rule node together with the corresponding input data automatically prefilled in the Test Bench.
* Added support for Amazon Bedrock AI as LLM provider for AI Assistant.
* Management API rule creation can now create missing folder paths via `createFolder=true`.
* Improved rule validation when creating rule via Management API. **There may be a small change in behavior when creating rules with invalid functions.**
* Unified interpretation of implicit rule version in Management API endpoints. Starting with this version, all endpoints interpret missing rule version as LATEST. **This change involves a small change in behavior for certain endpoints.**
* Updated DB Indexing mechanism — it is now more robust and logs detailed index diagnostics.
* Minor bug and UI fixes

### Version 1.25.1 - 4/2026

* AI Agent Rule - New rule type able to call a selected LLM, process input data and return the AI-generated response. Extremely useful for fuzzy logic, data extraction from written text, and other advanced tasks. Bring your own model, add explainability layer, and connect AI Agent Rule in your process via a native Decision Flow node.
* Rule Testing - Build regression tests for your rules and easily run test suites to verify desired rule behavior. New [management API endpoints](../../api/rule-testing-api.md) available.
* Decision Table Upgrade - Enhanced design of our most used rule type providing fully **spreadsheet-like experience**, making Decision Tables very easy to work with for users familiar with tools such as Excel or Google Sheets.
* Improved design of rule input/output model
* Improved handling of variables in Flows - Data dictionary now shows only variables reachable from the respective node. This keeps data dictionary clean and allows for faster orientation.
* Minor bug and UI fixes

### Version 1.24.2 - 4/2026

* [Organization Departments](../../organization/departments/) - new Resources section, new Departments section, new Department Manager Organization role. Departments group Teams, Spaces, and Space Roles into independent units managed by Department Managers.
* [AI Assistant](../../ai-assistant/about-ai-assistant.md#ai-assistant-chat-history) - AI Assistant is now available in the DecisionRules. It can help you create a Decision Table, Scripting Rule, answer you questions, navigate through the app, and so on. Also it brings the capability to connect your own AI provider. For more details, see the [About AI Assistant](../../ai-assistant/about-ai-assistant.md) page. How to setup new application see the [decisionrules-ai-engine.md](../../decisionrules-applications/decisionrules-ai-engine.md "mention") page.
* Updated [prerequisites.md](../../other-deployment-options/docker-and-on-premise/prerequisites.md "mention") for proper application operation
* Improved UX when importing rules - you can now **drop files** straight to the folder structure.
* Improved rules list - we now support sorting by last updated timestamp.
* Small improvements in Lookup Tables
* Blank rules added to Templates modal
* Business Rule node in Flows improvements - it now returns rule alias, version and id.
* Minor bug fixes

![](<../../.gitbook/assets/eu-funding-black.DWDgTPff_nP4qC (2).webp>)

### Version 1.23.1 - 1/2026

* [Lookup Tables](../../rules/lookup-table/). New type of rule enabling to store and query lookup tables with optimized performance and easier editing when compared to Decision Tables. Also allows to define Decision Table valid values by a Lookup Table.
* New [Statistics](../../profile/statistics.md) Dashboard, improved [Limits](../../profile/limits/) overview and [Organization Linking](../../organization/settings.md#linked-organization). (If you want to see all statistics from multiple organizations on one place, you can link your organizations under a single Managing Organization. You will then be able to see all the statistics from the Managing Organization.)
* [OAuth](../../api/api-keys/enterprise-oauth-m2m/) authentication for machine-to-machine communication (Solver API).
* [Templates](../../rules/rule-list.md#templates) have been redesigned and improved.
* [environment-info.md](../../environment/environment-info.md "mention") section for managing the whole environment.
* Redesign of the profile section
* Migration of private space into an organization: Learn how to migrate a space on the [space-migration.md](../../space/space-info/space-migration.md "mention") page.
* Added new RAW\_VALUE function: returns the input value without auto-casting, preserving the original data type. More details and examples in [list of Data functions](../../rules/data-types-and-functions/operators/functions/data.md#keep-the-same-type-without-auto-casting-raw_value).
* New API endpoint for statistics. More details can be found [here](../../api/management-api.md#statistics).
* Solver accepts any Execution Strategy - fallback to Standard strategy if invalid strategy is used. See the latest strategy information [here](../../rules/common-rule-features/execution-strategy.md).
* Support for cloning specific [historical version](../../rules/common-rule-features/rule-history.md) of rule.
* Info and Help - added possibility to create a report file with recent errors
* Minor bug and UI fixes

![](<../../.gitbook/assets/eu-funding-black.DWDgTPff_nP4qC (2).webp>)

### Version 1.21.4 - 10/2025

* Refreshed authentication experience – The login, registration, password recovery pages etc. have been redesigned for a smoother and more intuitive experience.
* New rule templates – Additional ready-to-use templates have been added, helping you start building your rules faster.
* General improvements and fixes – We’ve made several minor bug fixes and UI enhancements to improve overall stability and usability.

### Version 1.21.3 - 10/2025

This release delivers major enhancements, including the ability to convert Rule Flows into Decision Flows, new strategies and options for Business Rules and Decision Tables, and improvements to version management. It also introduces a broad application redesign that modernizes key areas of the app for a smoother, more consistent experience, along with stronger validations, enhanced security, and improved error handling to ensure safer and more reliable usage.

We’ve prepared a [dedicated page](../major-updates/changes-in-version-1.21.2-09-2025.md) that describes these updates in more detail:

* Possible to convert Rule Flow into Decision Flow, see [rule-flow-convertor.md](../../rules/rule-flow/rule-flow-convertor.md "mention")
* New Business Rule flow node version
  * **Scripting Rule results unwrapped** — Scripting Rule now returns a single object instead of array.
    * **Remapping needed** — for details, see [#business-rule](../../rules/flow/flow-nodes-overview.md#business-rule "mention")
  * **New Array strategy** — for Decision Tables you can choose an Array strategy to match multiple values.
  * **Select latest version** — you can set a rule to use its latest version.
* **Application Redesign** – Modernized look and usability improvements across Decision Tables, Decision Trees, Scripting Rules, Decision Flows, Rule Settings, and Event Logs. \[[Read more →](../major-updates/changes-in-version-1.21.2-09-2025.md#application-redesign-phase-2)]
* **Validations, Security, Error Handling & more** – New validations and constraints across rules, organizations, API keys, SSO configs, and roles, plus exploit prevention, rate limits, and enhanced error responses for better debugging. \[[Read more →](../major-updates/changes-in-version-1.21.2-09-2025.md#validations-security-and-more)]
* Minor bug and UI fixes

{% hint style="danger" %}
**IMPORTANT**: Due to the aforementioned changes, some API requests may no longer function as they did before. Please refer to the detailed changes page and review your implementation, testing your integrations to ensure compatibility. If you encounter any issues, don’t hesitate to contact our support team.
{% endhint %}

![](<../../.gitbook/assets/eu-funding-black.DWDgTPff_nP4qC (2).webp>)

### Version 1.21.1 - 9/2025 <a href="#version-1.20.4-8-2025" id="version-1.20.4-8-2025"></a>

* Integration Flow - new rule type for long running processes
* Workflow rule name changed to Decision Flow - new name, same powerful rule
* Jobs - long running processes with new endpoints for smooth integration
* Webhooks - set Webhook to automate Job state logging
* DB Connectors - set the connection and query your database using new Flow nodes. A list of the supported databases, along with instructions on how to set the connectors up, can be found [here](../../rules/flow/flow-nodes-overview.md#relational-database-query-nodes)
* REST API Credentials Connector
  * This Connector securely stores sensitive Authorization data (e.g., API Key)
  * Added the option for REST API Client Node to select the Connector
* Settings - new Profile section where you can set you your preferable language
* Added new default roles to organizations fully managed by DecisionRules
* Changed visualisation of Decision and Integration Flow connection lines to be more angular
* Support for CosmosDB vCore cluster (DB\_TYPE = COSMOSDB\_VCORE)
* Minor bug and UI fixes

<div align="left"><figure><img src="../../.gitbook/assets/image (370).png" alt="" width="188"><figcaption></figcaption></figure></div>

### Version 1.20.4 - 8/2025 <a href="#version-1.20.4-8-2025" id="version-1.20.4-8-2025"></a>

* New endpoint added to the Management API for **creating a new version of an existing rule** – see details: [#create-new-rule-version](../../api/management-api.md#create-new-rule-version "mention")​
* **New TEXT function**: Converts any input (number, string, object) into text, simplifying text creation without the need for other functions ([read more](../../rules/data-types-and-functions/operators/functions/text.md#text-text))
* **Improved folder and rule filtering**: Filter by latest version, hide published, hide pending, or filter by rule type
* **Decision Table update**: Condition cells now support empty values
* Minor bug fixes

<div align="left"><figure><img src="../../.gitbook/assets/image (370).png" alt="" width="188"><figcaption></figcaption></figure></div>

### Version 1.20.3 - 7/2025

* **Rule Variables**: Displayed as plain text instead of parsed JSON to reduce confusion (no functional changes).
* **Function Validation**: Added warnings for:
  * Leading/trailing commas
  * undefined values (including for nested functions)
* **Permissions**: Fixed warning alerts when changing permissions for Spaces.
* **Rule Locking**: Locked rules can no longer be forked or overwritten by new imports. ([read more](../../rules/common-rule-features/rule-lock.md#what-can-not-the-user-do-with-the-locked-rule))
* **Search Fixes**: Resolved partially broken search in _Organizations → My Org → Statistics_
* **Google Login**: Your profile picture is now displayed upon login with a Google account.
* **Other**: Minor bug fixes and UI improvements.

### Version 1.20.2.1 - 6/2025

* Removed an unnecessary health-check call that could potentially cause delays in certain environments.

### Version 1.20.2 - 6/2025

* Minor bug fixes

### Version 1.20.0 - 5/2025

* Major app redesign — read more on a [1.20.0 dedicated page](../major-updates/changes-in-version-1.20.0-4-2025.md)
* New AI Assistant — see the [AI Assistant](https://app.gitbook.com/s/-MN4F4-qybg8XDATvios/ai-assistant) docs and [AI Assistant Setup](../../ai-assistant/assistant-setup/) to configure it in your environment
* Reorganization of Documentation — if you are reading this, you are in version 2 of the Docs. You can switch to version 1 at the top of the menu.
* Updated logo placement in the new layout — to align with the new interface design, the logo area now has fixed dimensions. Please ensure your custom logo follows the updated [Brand Logo Guidelines](../../other-deployment-options/docker-and-on-premise/white-labeling.md) for optimal display.
* Improved indexing strategy for Azure Cosmos DB
* New configurable partition key for audit logs — see the extended [Environment Variables](../../other-deployment-options/docker-and-on-premise/containers-environmental-variables.md#optional-server-environment-variables) list.

<div align="left"><figure><img src="../../.gitbook/assets/FinancovanoEU.png" alt="" width="188"><figcaption></figcaption></figure></div>

### Version 1.19.5 - 2/2025

* Added new Environment variable IN\_MEMORY\_RULE\_COUNT
* New NUMHASH function in Decision Tables and Decision Trees
* Minor bug fixes

### Version 1.19.4 - 2/2025

* Improve performance for bulk solve in Workflow
* New [Debug node](../../rules/flow/flow-nodes-overview.md#debug) in Workflow
* Search functionality in Workflow
* Minor Bug fixes

<div align="left"><figure><img src="../../.gitbook/assets/FinancovanoEU.png" alt="" width="188"><figcaption></figcaption></figure></div>

### Version 1.19.3 - 12/2024

* Offline Licensing capability
* UI performance and usability improvements
* Bug fixes

<div align="left"><figure><img src="../../.gitbook/assets/FinancovanoEU.png" alt="" width="188"><figcaption></figcaption></figure></div>

### Version 1.19.2 - 11/2024

* Improving the usage of Redis when solving rules.
* Added support for Redis cluster mode. This mode can be enabled using an environment variable: REDIS\_MODE. More information can be found here: [https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/redis-cluster-modes-enabled-and-disabled.html](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/redis-cluster-modes-enabled-and-disabled.html)
* Added support for Redis read replicas. It is now possible to specify a Redis connection string for write replicas and read replicas. Connections for write replicas use an existing environment variable: REDIS\_URL. A new environment variable has been created for read replica connections: READER\_REDIS\_URL.
* Added a new option to specify a Redis TLS certificate using a file path. This is possible using the new environment variable: REDIS\_CACERT\_PATH.
* Added the ability to terminate the Redis connection if the specified certificate verification fails. This is possible using a new environment variable: REDIS\_REJECT\_UNAUTHORIZED

<div align="left"><figure><img src="../../.gitbook/assets/FinancovanoEU.png" alt="" width="188"><figcaption></figcaption></figure></div>

### Version 1.19.1 - 11/2024

* Major release with important new features and improvements
* New workflow feature
* Decision table design and functionality upgrade
* Calculation columns in decision tables
* New "Integrations" section accessible for each rule. It contains ready-to-use code snippets for all the [DecisionRules' SDKs](https://docs.decisionrules.io/doc/sdk-and-integrations/languages-frameworks), as well as two new additions:
  * Excel Add-in ([read more](https://docs.decisionrules.io/doc/sdk-and-integrations/excel-add-in))
  * Swagger implementation
* Redesign of the user authentication and onboarding pages (functionality remains the same)
* Minor redesign of the DecisionRules app - font, button and icon changes
* Performance boost
* Minor bug fixes
* See changes in detail on a [dedicated page](../major-updates/changes-in-version-1.19.0-10-2024.md)

<div align="left"><figure><img src="../../.gitbook/assets/FinancovanoEU.png" alt="" width="188"><figcaption></figcaption></figure></div>

### Version 1.18.4.5 - 10/2024

* Minor bug fixes for organization spaces

### Version 1.18.4.4 - 10/2024

* Support for defining TLS certificate when connecting to mongo DB. More information: [https://www.mongodb.com/docs/drivers/node/current/fundamentals/connection/tls/#provide-certificate-filepaths](https://www.mongodb.com/docs/drivers/node/current/fundamentals/connection/tls/#provide-certificate-filepaths)

### Version 1.18.4.3 - 10/2024

* Add support for measurement. Adds the ability to enable measurement using the new env variable: **MEASUREMENTS**. If measurement is enabled, we get advanced statistics on how long it took to solve the rule.

### Version 1.18.4.2 - 10/2024

* Updated packages on both client and server, thus removing some known vulnerabilities.
* Redis performance improvement
* Minor bug fixes

### Version 1.18.4 - 08/2024

* Bug fix in scripting rule solver. Should have no effect on rule evaluation.
* Fixed minor issues with CosmosDB

### Version 1.18.1 - 04/2024

* Organizations
  * Organizations serve for managing users, spaces, and access control under one billing account. Read more [here](../../organization/organization-introduction.md).
* Design improvements
  * Sidebar
    * Menu item **Users & Roles** renamed to **Space Settings**
    * **New** menu item Organizations
  * Navigation bar
    * Indicator of **Current Space** moved to left side of navigation
  * Select space dialog. Read more [here](https://docs.decisionrules.io/doc/teamwork/spaces#change-your-space).
* Folder API
  * New addition to our Management API that let's you programatically Create, Read, Update (move and rename) and Delete Folders (including their contents)
* Folder Path Functionality
  * The new Folder API and some of our older endpoints can now target rules and folders not only by their IDs or Aliases but by leveraging the ?path=/ query parameter.
* Console logs
  * Refactored creating and saving console logs
  * Console logs now work in bulk solve
  * Note that format of console log data has been changed
* Minor bug fixes

### Version 1.17.4 - 02/2024

* Fixed edge case bug in DecisionTree solver - automated retesting of decision trees recommended
* Minor bug fixes

### Version 1.17.3 - 02/2024

* **Decision Tree Comparison -** Added a feature that lets users compare two Decision Trees and easily identify the differences between them. Read more [here](../../rules/common-rule-features/rule-comparison/decision-tree-comparison.md).
* Rule Lock - Added a feature that lets users with according permission lock / unlock rule. Read more [here](https://docs.decisionrules.io/doc/other/rule-lock).
* Added excluded and included condition columns options in SOLVE function.
* Portuguese language support - We are now fully supporting Portuguese.
* Updated packages on both client and server, thus removing some known vulnerabilities.
* Minor bug fixes.

### Version 1.17.0 - 11/2023

* New isolated virtual machine environment for scripting rules solver
* Improved error messages in scripting rules. **Note that this improvement involves a small change in behavior.**
* Rule evaluation timeout is now returning status code 400 instead of 408
* Vulnerability fixes
* Decision Table Comparison - Added a feature that lets users compare two Decision Tables together to identify differences between the tables. Read more here.
* Export Folder - exporting the selected folder and its contents to JSON format
* Import Folder - importing folder and its contents into the selected folder
* Show Dependencies - presents all dependencies in a tree-like structure. This visualization is providing providing a clear overview of how rules are interconnected
* Added new endpoints to Management API for export folder, import folder, show dependencies
* Minor bug fixes

### Version 1.16.2 - 8/2023

* Bug fixes
* We added a Teamwork indicator for rules, which tells you who is currently viewing the same rule as you. This functionality allows you to avoid interference between changes made by multiple individual editors at the same time (BETA version)
* Added filter in folders - you can filter rules by state (published/unpublished)
* Improvements in the UI
* Notification toaster can now be closed by a click
* Change of format in the default string logger
* Added Spanish language
* Improved error handling in Kafka Solver
* Verbose logging
* Added ability to set pool size for db
* Changed solver call policy, where you are now able to call rules from the app itself without api keys read permissions.
* Added the functionality of comparing scripting rules. It is now possible to view the differences between two scripting rules and edit the primary scripting rule, reflecting the differences in any way you like. This feature will greatly simplify handling conflicts between distinct versions of scripting rules.
* Decision table performance optimization (unsubscribing from observables, less rendering after changes)
* Added HTTP calls limit for decision trees and scripting rules (applies the same limit policy as decision tables)
* New improved server-side infrastructure for rule, rule-flow and APIs
* Introduced wide support for using rule alias instead of rule ID in almost all endpoints of Solver & Management API
* Improved security and performance, mostly regarding operations with rules (and rule flows), like getting, solving, and managing rules

### Version 1.15.3 - 5/2023

* Bug fixes.
* Revised Kafka integration for the solver.
* Changed solver call policy, where you are now able to call rules from the app itself without API keys read permissions.
* Columns of Decision Tables are now resizable! Drag and drop the edges of column headers to resize their corresponding columns.
* Improved the search functionality of Decision Tables.
* Decision Tables now remember your scroll position and automatically scroll there when you refresh the application or leave and re-enter the table.

### Version 1.15.0 - 4/2023

* Added support for languages and a translation to Czech
* Minor changes of the test bench
* Change docker containers to rootless. Now the server and BI containers run under a non-root user. The client container is released in two types with respect to this option. The type can be selected using the tag.
* Bug fixes and improved performance

### Version 1.14.5 - 3/2023

* New `REDIS_CACERT` environment variable that allows setting a ca certificate for TLS connection with Redis.

### Version 1.14.4 - 3/2023

* Improvement in several functions, namely AND, OR, TEST, SOLVE & the HTTP functions. These now accept null and {} as valid inputs. This further expands their possible usage. **Note that this improvement involves a small change in behavior.**

### Version 1.14.3 - 3/2023

* Bug fix of the Rule Alias field and the Simple JSON editor.
* Bug fix concerning the interpretation of numbers in functions.
* Improvement in the evaluation of empty array. From now on, empty array is considered a valid value and can enter the evaluation of functions. This allows to work with empty array in the context of functions. **This improvement involves a change in behavior.** If there is a chance of passing an empty array as input data in one of your decision tables or decision trees, **please test the respective rule** to make sure the present change does not affect your logic.
* Improvement in the evaluation of the functions EQ, NE and ARRAY\_INCLUDES. These functions now accept null and {} as valid inputs. Thanks to this, you may for example check if a variable equals null. **This improvement involves a change in behavior.**
* New `REDIS_PING_INTERVAL` environment variable that allows to set the duration (in milliseconds) for which the server pings the Redis server.

### Version 1.14.2 - 2/2023

* Fix docker image vulnerabilities
* New `LOGGER_TIMESTAMP_UTC` environment variable that allows setting whether the timestamp in the logs will be in UTC or not

### Version 1.14.1 - 2/2023

* Added support for using functional expressions (like functions or variables) inside JSON within functions. Thanks to this, you can freely combine objects, arrays and the DecisionRules functions to introduce custom logic. This is a very powerful tool when using integration functions like SOLVE or for advanced data transformations. [Read more about JSON and functions](../../rules/data-types-and-functions/operators/functions/functions-and-json.md).
* Update in the evaluation of variables. We are no longer casting primitive values (e.g. numbers or boolean values) saved within variables to string; instead, we keep their original type. Together with this change, we have improved the ability of several functions to cast their arguments to the type they need for evaluation. Please beware that **this enhancement involves a change in behavior.**
* Multiple minor bug fixes.
* Small improvement in the rule flow designer layout.
* Bug fix in the Management API. Creating rule via Management API now returns an error when the rule with given `ruleId` and `version` already exists.
* Bug fix involving duplicate rule aliases on multiple spaces.
* Improved zoom in decision trees.
* Status of rules is now visible thanks to coloring in the folder menu.
* New logger now allows to have logs in JSON format.

### Version 1.13.1 - 01/2023

* Added the [ELSE operator](../../rules/data-types-and-functions/operators/general-operators.md#else-else) in decision tables which allows, among other things, to add the so called default row. The ELSE operator returns true if no row has been triggered before so it is useful for defining fallback rows.
* Bug fix involving duplicate rule aliases on multiple spaces of the same user.

### Version 1.13.0 - 12/2022

* Improved hinting for functions, in particular their arguments. You can now see the hint as you write the function.
* Bugfix involving calling of rules in foreign spaces of the same user.
* Bugfix in the interpretation of the backslash character. **This bugfix involves a change in behavior.** Please consult our documentation of [Functions](https://docs.decisionrules.io/doc/decision-tables/functions#values) for details about the current behavior. If you were not using double backslash or backslash in combination with the double or single quotes character, you do not need to worry about this change.
* Bugfix involving the situation in which an input cell of type function is evaluated to a non-boolean value. From now on, such a case will result in an error and the condition will be interpreted as false. **This bugfix involves a change in behavior.** However, it only affects ill-defined rules.
* Enhancement in the behavior of OR function. When a single argument is found to be true, the other values are not validated anymore (they do not even need to be boolean) and the result is automatically casted to true. **This enhancement involves a small change in behavior.**
* New `options` property allowing to configure the rule solver. For a decision table, it is now possible to include or exclude specific condition columns when calling the solver. See the documentation of [Rule Solver API](https://docs.decisionrules.io/doc/api/rule-solver-api) for details.
* Audit is now active in Trial by default so new users can freely test this feature.
* Adjusted message when owner of teammate space does not have activated Audit.
* Added the `ruleAlias` property to all the rules and rule flows. Rule alias works the same way as rule ID but can be edited by the user and is better human-readable. It can be used to refer to rules in other rules as well as in API calls. It stays untouched when the rule is cloned or exported and imported which greatly simplifies manipulation with rules.
* Changing invitation to Space. You can select from users which you have in other spaces now.
* Shrunk cells now have the same width for all columns. This allows for better scrolling of Decision Tables without horizontal jumps.

### Version 1.12.1 - 11/2022

* Bugfix in getting right limits when saving RuleFlow.
* Bugfix with invite users into space. Now is validation case insensitive.
* Bugfix debug data on DecisionTree
* Bugfix defining and solving RuleFlow
* Bugfix invitations Bugfix import rules from xslx and csv Improve function validation
* Added ROUNDE DecisionRules function that rounds number to even
* Fix docker image vulnerabilities

### Version 1.12.0 - 10/2022

* bug fixes
* added functionality where you can add rule of type RuleFlow to the vertex in another RuleFlow rule
* improved DecisionTable solver performance

### Version 1.11.4 - 12/2022

* Fixed the bug when the function did not display its value if it was a simple integer (1, 10, etc.).

### Version 1.11.0 - 9/2022

* minor bug fixes
* fixed buggy date functions added
* enhanced DecisionRules table function validations
* added option to omit quotes on simple strings, complex string expressions (more than 2 words or string containing special characters \[+,-,_,/]) still needs quotes on the start and on the end._
* _added support for arithmetic operations (_,-,/,+,%) in functions (1+1).
* functions SUM, AVG, MIN, MAX, COUNT, MEDIAN, CONCAT, CONCAT\_WS, AND, OR now can accept array as parameter. functions EQ and NEQ now accepts arrays and objects.
* improved DecisionTable performance on big rules.
* added new functions hinting in DecisionRules tables, trees and SccriptingRules new HTTP functions that can be called within DecisionTable or DecisionTree and perform basic HTTP calls with methods as GET, POST, PUT, PATCH, DELETE. Documentation page: [integration-functions.md](../../rules/data-types-and-functions/operators/functions/integration-functions.md "mention")
* new SOLVE functions that can perform solving of other rules within DecisionTable, DecisionTrees and ScriptingRules. Documentation page: [integration-functions.md](../../rules/data-types-and-functions/operators/functions/integration-functions.md "mention")

<figure><img src="../../.gitbook/assets/image (2) (2) (1).png" alt="DecisionTable with HTTP and SOLVE methods implemented"><figcaption><p>DecisionTable with HTTP and SOLVE methods implemented</p></figcaption></figure>

* enhanced functions editor for DecisionTable and DecisionTrees
* enhanced visuals of DecisionTable
* enhanced visuals of DecisionRules dashboard panel
* Added possibility to perform an offline invitation to the space.
* fixed bug with DecisionTable filter
* fixed bug with moving rules to another space
* support of async/await in ScriptingRules
* added RE function that creates ReGex expresion.
* added TEST, MATCH, REPLACE, SPLIT that accepts RE functions as arguments

### Version 1.10.0 - 8/2022

#### Audit Logging

Completely new feature that allows users to audit their rule solves. If the audit logging is turned on a given rule, it will create a detailed audit log with useful information after every solve of that rule. Audits have information about the Input/Output, execution time, timestamp, rule metadata, debug data and other useful information.

![](<../../.gitbook/assets/image (7) (2).png>)

{% hint style="success" %}
Click here to learn more about [Audit Logging](../../business-intelligence/audit-logs.md).
{% endhint %}

* Bug fixes
* Improved design

### Version 1.9.3 - 8/2022

* Enhanced automatic vulnerability scanning
* Transition to Node.js 16 LTS

### Version 1.9.2 - 8/2022

* Added new functions ARRAY\_REDUCE, PICK and improved function DATE
* Removed vulnerabilities and reduced unnecessary packages

### Version 1.9.1 - 7/2022

* Fixed bug with importing rules in xlsx format
* Added new functions ARRAY\_MAP, ARRAY\_AND & ARRAY\_OR
* Bug fixes

### Version 1.9.0 - 7/2022

* Walkthrough tutorial
* New visual debug mode for Decison Tables and Decision Trees
* Easy copy/paste SDK examples in test bench
* Improved space statistics design
* Modified debug console outputs to be more human readable
* Bug fixes
* Improved solver performance
* RuleFlow is now callable within ScriptingRules

### Version 1.8.2 - 6/2022

* Fixed CosmosDB compability mode.
* Added new env. variables for specifiing database type
* Improved TELEMETRY, log now contains rule id

### Version 1.8.1 - 6/2022

* Added TELEMETRY
  * Telemetry enables measurement of [SOLVER API](../../api/rule-solver-api/rule-solver-api-1.md) performance on request basis
  * Telemetry can be switched on using [environment variable](../../other-deployment-options/docker-and-on-premise/containers-environmental-variables.md)
* Minor bug fix

### Version 1.8.0 - 6/2022

#### Decision Trees <mark style="color:purple;">BETA</mark>

Brand new way to express your business rules. You can use IF, THEN, ELSE, CONDITIONS and RESULTS elements. Everything is draggable! You can use Decision Trees with current Solver API, so you don't have to make integration changes. Decision Trees also works with Scripting rules and RuleFlow and of course Decision Trees are supported in [Management API](../../api/management-api.md) and [new SDKs](https://app.gitbook.com/s/-MN4F4-qybg8XDATvios/integrations)

* Redesigned app layout to better match current corporate design
* Generate PDF from Decision Tree
* New option to log in via Microsoft account
* Rules sorting according name and last user attributes
* Preset Values in Test Bench
* Clear Debug console
* Minor bug fixes
* [Added ARM64 Support](https://www.decisionrules.io/articles/decisionrules-supports-arm64-in-on-premise-installations)

### Version 1.7.2 - 4/2022

* Non-technical user friendly Test bench
* Decision Tables
  * Ability to specify valid-from and valid-to on each row
* Management API Changes
  * Create RuleFlow
  * Update RuleFlow
  * Read RuleFlow
  * Delete RuleFlow
  * Export RuleFlow with all rules
  * Import RuleFlow with all rules
* Password can be longer than 14 characters
* Import / Export RuleFlows with all rules in one package
* You can restrict user registration and login within selected domains [#server-env-variables](../../other-deployment-options/docker-and-on-premise/containers-environmental-variables.md#server-env-variables "mention")
* Swagger API Host domain changes according the ENV variable [#server-env-variables](../../other-deployment-options/docker-and-on-premise/containers-environmental-variables.md#server-env-variables "mention") if needed
* RuleFlow general improvement
* Minor bug fixes
* New environmental variables for SSO
  * SAML\_CERT
  * SAML\_CALLBACK\_URL

### Version 1.6.3 - 4/2022

* minor bug fixes
* excel export now has data types in result columns

### Version 1.6.2 - 3/2022

* minor bug fixes

### Version 1.6.0 - 3/2022

* see version 1.6.0 of public cloud

### Version 1.5.1 - 02/2022

* New Login / Register / SSO Forms
* New [Evaluate All strategy](../../rules/common-rule-features/execution-strategy.md) for decision tables
* Minor bug fix

### Version 1.5.0 - 01/2022

* Added tags for all types of rules
* Added rule tagging in rule management API
* Fixed bug with page redirecting
* Fixed bug with dates computation
* You can now delete user in on-premise version
* License key are now limited by number of users, not running instances
* Better Rule Variables validations
* Fixed slow DT loading on huge rules.
* DT header is now sticky
* Added better SSO support

### Version 1.4.0 - 12/2021

* Same changes as 1.4.0 cloud
* Improved performance
* Fixed rare bug with license key validation
