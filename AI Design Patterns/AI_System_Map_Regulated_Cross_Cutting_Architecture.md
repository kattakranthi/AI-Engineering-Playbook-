# AI System Map – Regulated Cross-Cutting Architecture

## 1. What is a Regulated AI System?

A regulated AI system is an AI application designed to operate in industries where security, privacy, compliance, auditability, explainability, and governance are mandatory.

Examples of regulated industries:

- Banking and financial services
- Healthcare and pharmaceuticals
- Insurance
- Legal services
- Government
- Retirement and wealth management

In these industries, an AI application cannot simply generate an answer. It must generate a reliable, secure, traceable, and compliant answer.

## 2. AI System Architecture – High-Level Map

```text
                  USER / CLIENT APPLICATION
                           |
                           v
                    API GATEWAY
                           |
             Authentication / Authorization
                  OAuth2 / OIDC / JWT
                           |
                           v
                 AI ORCHESTRATION LAYER
                  Python / FastAPI
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
    Input Guardrails   Prompt Manager   Policy Engine
          |                |                |
          +----------------+----------------+
                           |
                           v
                    AI WORKFLOW
                 LangGraph / Agents
                           |
             +-------------+-------------+
             |                           |
             v                           v
        RAG PIPELINE                MCP TOOLS
             |                           |
       Query Embedding             Tool Registry
             |                           |
       Vector Database              Tool Execution
             |                           |
       Hybrid Search                External APIs
             |                           |
       Reranking                         |
             |                           |
             +-------------+-------------+
                           |
                           v
                    LLM PROVIDER
                 Azure OpenAI / LLM
                           |
                           v
                   OUTPUT GUARDRAILS
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
         PII Check     Hallucination   Policy Check
                       Validation
             |             |             |
             +-------------+-------------+
                           |
                           v
                    RESPONSE TO USER
                           |
                           v
                 AUDIT / OBSERVABILITY
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
         Audit Logs    Monitoring     Compliance
         Traceability  Metrics        Reporting
```

## 3. Cross-Cutting Concerns

Cross-cutting concerns are capabilities that apply across multiple components and services rather than belonging to a single business function.

### 3.1 Security

Security protects the AI application, users, data, tools, and infrastructure.

Key capabilities:

- Authentication using OAuth2/OIDC.
- Authorization using RBAC and ABAC.
- JWT token validation.
- Encryption at rest and in transit.
- Secrets management using Azure Key Vault or AWS Secrets Manager.
- Network isolation and private endpoints.
- Least-privilege access.
- Service-to-service authentication.

Example:

A financial advisor can only access investment information belonging to authorized clients.

### 3.2 Data Privacy

Protects confidential and personally identifiable information.

Key capabilities:

- PII detection and masking.
- Data classification.
- Data minimization.
- Tenant isolation.
- Encryption.
- Data retention policies.
- Secure deletion.
- Sensitive data access controls.

Example:

Before sending a customer query to an LLM, sensitive account numbers and personal identifiers can be masked.

### 3.3 AI Governance

Ensures AI applications operate within organizational and regulatory policies.

Key capabilities:

- Model approval and inventory.
- Model version tracking.
- Prompt version management.
- Dataset lineage.
- Risk classification.
- Human-in-the-loop approval.
- Model evaluation.
- Bias and fairness assessments.
- Change management.

Example:

A compliance document review agent must be approved before deployment, and changes to its model or prompts must follow the organization's governance process.

### 3.4 Guardrails

Guardrails enforce rules before and after LLM execution.

**Input guardrails:**

- Detect prompt injection.
- Detect malicious instructions.
- Validate user input.
- Detect sensitive information.
- Enforce token limits.
- Check user permissions.

**Output guardrails:**

- Detect hallucinations.
- Validate responses against retrieved documents.
- Detect PII leakage.
- Enforce response formats.
- Validate regulatory policies.
- Reject unsupported answers.

Example:

If a user asks for investment advice outside the approved scope, the system rejects the request or routes it for human review.

### 3.5 Observability and Monitoring

Provides visibility into the behavior and performance of the AI system.

Monitor:

- API latency.
- LLM response latency.
- Token consumption.
- Model errors.
- Retrieval accuracy.
- Hallucination rates.
- Guardrail failures.
- Tool execution failures.
- Agent execution traces.
- Cost per request.

Tools:

- Prometheus
- Grafana
- OpenTelemetry
- Azure Monitor
- CloudWatch

### 3.6 Auditability and Explainability

Every important AI operation should be traceable.

Capture:

- User or service identity.
- Request ID and correlation ID.
- Model name and version.
- Prompt version.
- Retrieved document references.
- Tool execution history.
- Guardrail decisions.
- Human approval decisions.
- Final response.
- Timestamp.

Important: Avoid logging raw sensitive information or secrets. Apply masking and access controls.

### 3.7 Reliability and Resilience

AI providers, vector databases, and external tools can fail.

Implement:

- Timeouts.
- Retries with exponential backoff.
- Circuit breakers.
- Rate limiting.
- Bulkheads.
- Idempotency.
- Fallback models.
- Graceful degradation.
- Dead-letter queues.

Example:

If the primary LLM provider is unavailable, the system can route requests to an approved fallback model, provided the fallback meets the required security and governance policies.

### 3.8 Multi-Tenancy

In enterprise AI, different customers or business units must have isolated data.

Implement:

- Tenant-aware authentication.
- Tenant-specific metadata.
- Vector database filtering.
- Database partitioning or separate collections.
- Tenant-specific access policies.
- Tenant-aware audit logging.

Example:

A retirement platform supports multiple record keepers. A participant from one record keeper must never retrieve another record keeper's information.

## 4. Regulatory Frameworks

| Framework | Primary focus |
|---|---|
| GDPR | Personal data privacy and protection |
| CCPA/CPRA | California consumer privacy |
| EU AI Act | AI risk classification and obligations |
| SOC 2 | Security, availability, confidentiality and related trust criteria |
| HIPAA | Protected health information |
| GLBA | Financial customer information safeguards |
| SEC regulations | Applicable securities and investment industry obligations |
| NIST AI RMF | AI risk management framework |
| ISO 42001 | AI management systems |

Note: Applicability depends on the organization, jurisdiction, system purpose, and data being processed.

## 5. Regulated AI Request Lifecycle

Consider a financial services chatbot.

1. User submits a question.
2. API gateway validates authentication.
3. Authorization checks user permissions and tenant.
4. Input guardrails detect malicious prompts and PII.
5. AI orchestrator creates the workflow.
6. RAG retrieves authorized documents.
7. Retrieved documents are checked for relevance and permissions.
8. LLM generates a response grounded in retrieved context.
9. Output guardrails validate the response.
10. Human approval is requested if required by policy.
11. Response is returned to the user.
12. Audit events and operational metrics are recorded.

## 6. Production Deployment Architecture

```text
                 CI/CD PIPELINE
                      |
             Code / Security Scan
                      |
              Model Evaluation
                      |
              Governance Approval
                      |
                 Deployment
                      |
                      v
             Kubernetes Cluster
                      |
              Ingress Controller
                      |
               FastAPI Services
                      |
              AI Orchestration
                      |
          +-----------+-----------+
          |                       |
          v                       v
      Vector DB                LLM Provider
          |                       |
          +-----------+-----------+
                      |
               Audit Services
                      |
              Monitoring Stack
```

Infrastructure considerations:

- Docker containers.
- Kubernetes orchestration.
- Horizontal pod autoscaling.
- Secrets management.
- Network policies.
- Private endpoints.
- CI/CD pipelines.
- Blue-green or canary deployment.
- Disaster recovery.
- Backup and restoration.

## 7. Interview Questions and Answers

### Q1. What are cross-cutting concerns in an AI architecture?

Cross-cutting concerns are capabilities that apply across the entire AI application, including security, privacy, governance, monitoring, auditability, reliability, and compliance.

They are not implemented as isolated business features. They are embedded into the architecture and enforced across the application lifecycle.

### Q2. How do you secure an enterprise RAG application?

I would implement authentication and authorization at the API gateway, enforce tenant-level access controls, encrypt data at rest and in transit, and apply metadata-based filtering during retrieval.

I would also implement input and output guardrails, prompt-injection protection, secrets management, and comprehensive audit logging.

### Q3. How do you prevent cross-tenant data leakage?

I would derive the tenant identity from the authenticated user's trusted claims rather than accepting it directly from the request.

I would enforce tenant filters at the database and vector retrieval layers, validate authorization before tool execution, and test isolation across tenants.

### Q4. How do you make an AI system auditable?

I would maintain correlation IDs and capture model versions, prompt versions, retrieved document references, tool execution events, guardrail decisions, and human approvals.

I would store audit events in a secure, access-controlled system with appropriate retention and tamper-protection policies.

### Q5. How do you handle hallucinations in regulated AI?

I would use RAG to ground responses in approved documents, rerank retrieved content, enforce source-based response generation, and apply output validation.

If the system cannot find sufficient supporting information, it should abstain instead of generating an unsupported answer.

### Q6. How do you handle prompt injection?

I would treat retrieved documents and user input as untrusted data.

I would implement input screening, instruction separation, tool permission checks, restricted tool execution, and output validation.

I would never allow an LLM to independently authorize sensitive operations.

### Q7. What is the difference between AI governance and AI guardrails?

AI governance defines organizational policies, accountability, risk management, and approval processes.

AI guardrails technically enforce specific policies during runtime, such as blocking malicious prompts, preventing PII leakage, and rejecting unauthorized responses.

### Q8. How would you design a compliant agentic AI application?

I would use a controlled orchestration layer with explicitly authorized tools, tenant-aware permissions, human approval for high-risk actions, input and output guardrails, and comprehensive audit trails.

The LLM can recommend actions, but authorization and execution must be enforced by deterministic application services.

## 8. Key Interview Takeaway

A production-grade regulated AI system must address more than model accuracy.

The architecture should provide:

1. Security – Who can access the system?
2. Privacy – What data can be accessed or exposed?
3. Governance – Is the AI system approved and controlled?
4. Guardrails – What inputs and outputs are allowed?
5. Observability – How do we monitor system behavior?
6. Auditability – Can we reconstruct important decisions?
7. Reliability – Can the system recover from failures?
8. Multi-tenancy – Can customers' data remain isolated?

**Architectural principle:**

Security, privacy, governance, and compliance must be built into the AI platform from the beginning, not added as an afterthought.
