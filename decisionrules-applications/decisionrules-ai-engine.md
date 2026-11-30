---
description: >-
  AI service for DecisionRules guidance, automation support, and specialized
  assistant workflows in Docker and On-Premise environments.
---

# DecisionRules AI Engine

{% hint style="success" %}
**Production Container**
{% endhint %}

## Introduction

DecisionRules AI Engine provides the AI-powered services used by DecisionRules AI Assistant and AI-assisted integrations. It accepts requests from DecisionRules Server, routes them to specialized agents, communicates with the configured AI provider, and returns streamed or complete responses.

Depending on the compatible App version, AI Engine supports capabilities such as:

* Documentation, Academy, navigation, and general assistance
* Decision Table, Scripting Rule, Lookup Table, and Decision Flow authoring
* Natural-language changes to Decision Tables, Scripting Rules, and Decision Flows
* Multi-rule process planning, generation, recovery, and import preparation
* Function-expression, test-input, test-suite, and rule-summary generation
* File attachments, space context, and suggested follow-up prompts
* AI-assisted Authoring MCP operations

AI Engine keeps model-specific processing separate from the main application runtime while integrating with DecisionRules Client, Server, and Distribution Server.

{% hint style="info" %}
AI Engine is optional. It is not required for a standard DecisionRules deployment without AI-assisted features.
{% endhint %}

## Requirements

AI Engine requires:

* A compatible DecisionRules Client and DecisionRules Server
* Access to [DecisionRules Distribution Server](decisionrules-distribution-server.md)
* Access to a supported AI provider
* Provider credentials configured at the organization, environment, application, or request level
* Enough CPU and memory for the expected workload

### Minimal Requirements

* 700 MB memory

### Version Compatibility

Use the AI Engine version that matches the deployed DecisionRules App version. **App version** means the compatible DecisionRules Client and Server version.

| AI Engine Version | Supported App Version(s)          |
| ----------------- | --------------------------------- |
| `1.5.0`           | `1.28.1`                          |
| `1.4.0`           | `1.28.0` ≤ App Version < `1.28.1` |
| `1.3.0`           | `1.26.2` ≤ App Version < `1.28.0` |
| `1.2.0`           | `1.26.1` ≤ App Version < `1.26.2` |
| `1.1.0`           | `1.25.2` ≤ App Version < `1.26.1` |
| 1.0.0             | `1.24.2` ≤ App Version < `1.25.2` |

{% hint style="warning" %}
Decision Flow Architect, Process Architect, and their related Authoring MCP tools require AI Engine **1.3.0 or later** together with DecisionRules App **1.26.2 or later**.

Revision-aware AI Assistant context and AI edits of a Decision Table’s name or description were introduced in DecisionRules App **1.28.0** with AI Engine **1.4.0**.

For the updated Skills, approvals, and draft selection workflows in DecisionRules **1.28.1**, use AI Engine **1.5.0**. Reviewed edits to existing rules in versioned Spaces require MongoDB transaction support.
{% endhint %}

## Setup

### Where to Get It

Choose a production image tag from [DecisionRules AI Engine on Docker Hub](https://hub.docker.com/r/decisionrules/ai-engine/tags) that matches your App version in the table above.

### Application Information

* Default port: `8084`
* Health endpoint: `GET /health-check` returns the service status and engine version.

### Before You Start

Make sure that:

* DecisionRules Client and Server use a compatible App version
* DecisionRules Server can reach AI Engine through `AI_ENGINE_URL`
* AI Engine can reach DecisionRules Distribution Server
* AI Engine can reach the selected AI provider
* Valid provider credentials are configured

See also:

* [Assistant Setup](../ai-assistant/assistant-setup/)
* [Environment Variables](../other-deployment-options/docker-and-on-premise/containers-environmental-variables.md), **AI Engine** tab
* [DecisionRules Distribution Server](decisionrules-distribution-server.md)
* [DecisionRules Client](client-app.md)
* [DecisionRules Server](server-app.md)

## Run the Container

Set `AI_ENGINE_TAG` to the compatible production tag you selected on Docker Hub. Use the same tag when pulling and running the image.

```bash
export AI_ENGINE_TAG='<compatible-production-tag>'
```

Replace `<compatible-production-tag>` with the published tag for your App version before running the commands below.

### Run with Docker

Pull the image:

```bash
docker pull "decisionrules/ai-engine:${AI_ENGINE_TAG}"
```

Run the container:

```bash
docker run -d \
  -p 8084:8084 \
  -e AIA_PROVIDER=openai \
  -e AIA_FAMILY=openai \
  -e AIA_MODEL=gpt-4o-mini \
  -e AIA_SECRET=YOUR_PROVIDER_SECRET \
  "decisionrules/ai-engine:${AI_ENGINE_TAG}"
```

If every request supplies its own AI configuration, the default provider environment variables are optional.

### Run with Docker Compose

Create a `docker-compose.yml` file:

```yaml
services:
  ai-engine:
    image: "decisionrules/ai-engine:${AI_ENGINE_TAG}"
    ports:
      - "8084:8084"
    environment:
      AIA_PROVIDER: openai
      AIA_FAMILY: openai
      AIA_MODEL: gpt-4o-mini
      AIA_SECRET: YOUR_PROVIDER_SECRET
```

Start the service:

```bash
docker compose up -d
```

### Verify the Deployment

After startup, confirm that:

* The AI Engine container remains healthy
* `GET /health-check` returns `status: ok` and the expected AI Engine version
* AI Engine can reach the configured provider
* AI Engine can reach DecisionRules Distribution Server
* A user with **Use AI Assistant** and the permissions for the action can complete a request from the client through DecisionRules Server

For AI Engine 1.3.0 or later, also perform a smoke test that creates a Decision Flow proposal and a Process Architect plan without importing them.

For DecisionRules **1.28.1** and AI Engine **1.5.0**, select **Ask for approval**, request a small rule change, and confirm it in chat. If Space Versioning is enabled, use an editable draft and reopen the conversation from that same revision. Verify the result in chat and in the saved rule. See the [updated Assistant Setup](../ai-assistant/assistant-setup/).
