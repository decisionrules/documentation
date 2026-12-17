---
description: >-
  Required services, optional components, and example sizing for a self-hosted
  DecisionRules deployment.
---

# Architecture and Components

A minimal self-hosted DecisionRules deployment runs two application containers, **the Client and the Server**. It also needs **a MongoDB-compatible database, Redis, and a valid DecisionRules licence**. The browser loads the Client and calls the Server API. Other applications can call the Server directly to evaluate or manage rules.

### Required components

| Component                       | What it does                                                                                                                                 | What to deploy or connect                                                                                                                                                                                                                               |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **DecisionRules Client**        | Serves the browser interface for authoring rules and managing spaces.                                                                        | Deploy the Client container. The standard image listens on port 80. The rootless image listens on port 4000. Set the Client’s API\_URL to a Server URL reachable from the user’s browser.                                                               |
| **DecisionRules Server**        | Exposes the Solver and Management APIs, evaluates rules, and runs background jobs by default. AERO and GAIA run inside the Server container. | Deploy one or more Server replicas behind a service or load balancer. The default container port is 8080. Replicas share the same MongoDB and Redis.                                                                                                    |
| **MongoDB-compatible database** | Stores application data such as rules, spaces and users.                                                                                     | Provision a supported MongoDB or compatible service, such as MongoDB Atlas, Amazon DocumentDB or Azure DocumentDB. Configure MONGO\_DB\_URI and the DB\_TYPE for your provider. Space Versioning requires a licence and a transaction-capable database. |
| **Redis**                       | Provides caching and internal processing for the Server.                                                                                     | Provision a supported Redis endpoint and configure REDIS\_URL. Use the connection mode that matches the Redis service.                                                                                                                                  |

### Deployment prerequisites

* **Licence.** Supply a valid DecisionRules licence. Online licensing needs outbound HTTPS to license.decisionrules.io. The offline option uses a supplied licence file.
* **Distribution Server.** Allow outbound HTTPS to distribution.decisionrules.io for DecisionRules-managed content such as templates and the function catalogue. The AI Engine also needs access to this service.
* **Platform and networking.** Provide a container runtime or Kubernetes cluster, access to the image registry, DNS, TLS and routing. Make MongoDB and Redis reachable from the Server and store credentials in your deployment’s secret management system.

### Optional components

| Component                      | When to add it                                                            | Deployment dependency                                                                                                                                                                                                                                                                          |
| ------------------------------ | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Business Intelligence (BI)** | To browse or query execution audit logs and feed reporting tools.         | Deploy the BI container on port 8082. Set its BI\_MONGO\_DB\_URI and the Client’s BI\_API\_URL. The audit data can use the existing MongoDB cluster or a separate cluster. For a separate cluster, set BI\_MONGO\_DB\_URI on the Server too so the writer and reader use the same audit store. |
| **AI Engine**                  | To use the DecisionRules AI Assistant and AI-assisted authoring.          | Deploy a version of the AI Engine compatible with the Server and Client. It listens on port 8084. Set AI\_ENGINE\_URL on the Server. Allow the AI Engine to reach the Distribution Server and the chosen model provider, and supply provider credentials.                                      |
| **Dedicated Jobs Server**      | To give long-running or high-volume background jobs independent capacity. | Run the DecisionRules Server image in jobs-only mode and configure the main Server replicas to leave job processing to it. They share the application database, which holds the job queue and results.                                                                                         |

Features such as SAML SSO and workflow connectors also need network access to the identity provider or external systems they use.

### Example sizing for a small deployment

This low-traffic AKS example uses the documented AERO sizing and Kubernetes resource requests. It includes a single replica each for BI and AI Engine. Background jobs run on the Server pods.

| Component                       | Quantity  | Starting size                                                                         |
| ------------------------------- | --------- | ------------------------------------------------------------------------------------- |
| **AKS worker nodes**            | 2         | D8as v5, each with 8 vCPU and 32 GiB RAM. Place one AERO pod on each node.            |
| **DecisionRules Server (AERO)** | 2 pods    | 4 vCPU and 4 GiB requested per pod, with matching limits.                             |
| **DecisionRules Client**        | 1 pod     | 0.25 vCPU and 128 MiB requested.                                                      |
| **BI Server (optional)**        | 1 pod     | 1 vCPU and 1 GiB requested. Audit data uses the application database cluster.         |
| **AI Engine (optional)**        | 1 pod     | 1 vCPU and 1 GiB requested. Capacity for inference is supplied by the model provider. |
| **MongoDB-compatible database** | 1 cluster | Example: Azure DocumentDB M25 with 2 burstable vCores, 8 GiB RAM and 32 GiB storage.  |
| **Redis**                       | 1 cache   | Example: Azure Managed Redis B1 with 1 GB cache capacity.                             |

The application pods request about 8.25 vCPU and 8.1 GiB RAM for the base deployment, or 10.25 vCPU and 10.1 GiB with BI and AI enabled. Allow additional capacity for Kubernetes and rolling updates. Database and cache sizes are illustrative and depend on rule traffic, data volume and audit retention.

### References

* [Deployment prerequisites and supported databases](https://docs.decisionrules.io/doc/other-deployment-options/docker-and-on-premise/prerequisites)
* [DecisionRules Server and solver sizing](https://docs.decisionrules.io/doc/decisionrules-applications/server-app)
* [Kubernetes setup with BI and AI Engine](https://docs.decisionrules.io/doc/other-deployment-options/docker-and-on-premise/setup/kubernetes-setup/kubernetes-setup-with-business-intelligence-and-ai-engine)
* [Platform-specific Helm charts](https://docs.decisionrules.io/doc/other-deployment-options/docker-and-on-premise/setup/kubernetes-setup/helm-charts.md)
* [Azure DocumentDB setup](https://docs.decisionrules.io/doc/other-deployment-options/docker-and-on-premise/setup/microsoft-azure-setup/database-azure-cosmosdb)
* [Azure Managed Redis setup](https://docs.decisionrules.io/doc/other-deployment-options/docker-and-on-premise/setup/microsoft-azure-setup/cache-azure-cache-for-redis)
