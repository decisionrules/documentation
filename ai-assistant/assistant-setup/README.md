---
description: Configure access and AI providers for DecisionRules AI Assistant.
---

# Assistant Setup

Use DecisionRules’ managed AI integration in Cloud, or run DecisionRules AI Engine with a supported provider in a self-hosted deployment.

## Cloud Version

DecisionRules manages the AI Engine, compatible application versions, and the default provider configuration. Access follows your subscription and Space Role. Free Trial, paid Lite, and higher plans include a plan-specific AI usage allowance.

Grant **Use AI Assistant** in **Organization → Space Roles** for users who need the panel. A Skill also requires the normal Space permissions for its action. See [Skills and permissions](../skills-and-permissions.md).

### Model and Usage Limits

The managed model can change as the service is updated. Your subscription determines AI usage limits. See the provider’s [Vertex AI data governance](https://cloud.google.com/vertex-ai/generative-ai/docs/data-governance) and [Gemini data governance](https://cloud.google.com/gemini/docs/discover/data-governance) documentation.

## Docker and On-Premise Versions

Run DecisionRules AI Engine alongside the DecisionRules applications. Configure **`AI_ENGINE_URL` on DecisionRules Server** so the Server can reach AI Engine. The browser connects through DecisionRules Server. See the **Server (required)** tab in [Environment Variables](../../other-deployment-options/docker-and-on-premise/containers-environmental-variables.md).

### Match the Application Versions

For the updated AI Assistant in **1.28.1**, use DecisionRules Client and Server **1.28.1** with AI Engine **1.5.0**. See the [Applications Compatibility Matrix](../../decisionrules-applications/applications-compability-matrix.md) for other versions.

Reviewed edits to existing rules in a versioned Space require MongoDB transaction support. Verify that your database and deployment topology support it before enabling these workflows.

### Configure an AI Provider

DecisionRules uses the first available configuration in this order:

1. [Organization provider](define-ai-provider.md)
2. [Environment provider](../../environment/ai-assistant-provider.md)
3. [AI Engine application defaults](../../decisionrules-applications/decisionrules-ai-engine.md)

Configure credentials through your deployment’s secret-management process. Check that AI Engine can reach the intended provider and that the Server can reach AI Engine.

### Next Steps

Check that `GET /health-check` returns `status: ok` and the expected AI Engine version. Send a request from AI Assistant under the intended Space Role. If Space Versioning is enabled, switch to an editable draft before testing a write. Select **Ask for approval**, approve a small test change, and confirm the result in chat and on the saved rule. Use the [AI Engine deployment guide](../../decisionrules-applications/decisionrules-ai-engine.md) for the container and verification steps.
