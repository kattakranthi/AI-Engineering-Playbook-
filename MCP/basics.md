# Model Context Protocol (MCP) – Interview Questions and Answers

## 1. What is MCP (Model Context Protocol)?

**MCP stands for Model Context Protocol.**

MCP is an open protocol that standardizes how AI applications connect to external tools, data sources, and services.

It allows an AI application or agent to interact with systems such as:

- Databases
- REST APIs
- File systems
- Enterprise applications
- Cloud services
- Search engines
- Internal business systems

Instead of implementing a separate integration for every AI application and every external system, MCP provides a standardized communication protocol.

### Example

Imagine an enterprise retirement assistant that needs to:

1. Retrieve a participant's retirement account information.
2. Retrieve investment fund details.
3. Calculate projected retirement income.
4. Explain the results to the participant.

Without MCP, developers might implement custom integrations for each external system.

With MCP, the AI application can connect to MCP servers that expose these capabilities as standardized tools.

**Interview answer:**

"MCP is an open protocol that standardizes communication between AI applications and external systems. It allows AI agents to discover and invoke tools, access resources, and use predefined prompts through a consistent interface. It helps make AI integrations reusable, modular, and easier to maintain."

---

## 2. Why do we need MCP?

Before MCP, every AI application needed custom integration logic for external systems.

For example:

- Application A integrates with a database.
- Application B separately integrates with the same database.
- Application C implements another integration.

This creates duplicated code and maintenance overhead.

MCP provides a standardized integration layer.

### Without MCP

```text
AI Application A ------ Custom Database Integration
AI Application B ------ Custom Database Integration
AI Application C ------ Custom Database Integration
```

### With MCP

```text
                 AI Applications
                /       |       \
               /        |        \
          MCP Client MCP Client MCP Client
               \        |        /
                \       |       /
                  MCP Servers
                 /     |      \
             Database  API   File System
```

### Benefits

1. Standardized integration.
2. Reusable tools.
3. Separation of concerns.
4. Easier integration with enterprise systems.
5. Tool discovery.
6. Better modularity.
7. Consistent communication between AI applications and external services.

---

## 3. Explain MCP architecture.

MCP has three main architectural components:

### 1. MCP Host

The host is the AI application that provides the user-facing experience and manages MCP connections.

Examples:

- AI assistant application.
- Enterprise AI application.
- Agent application.

Responsibilities:

- Manages the AI model interaction.
- Creates and manages MCP clients.
- Coordinates tool execution.
- Controls permissions and user consent.
- Combines tool results with model responses.

### 2. MCP Client

The MCP client is responsible for communicating with an MCP server.

Responsibilities:

- Establishes connections.
- Performs protocol initialization.
- Discovers available tools and resources.
- Sends tool execution requests.
- Receives responses from the server.

Typically, an MCP host manages one or more MCP clients.

### 3. MCP Server

The MCP server exposes capabilities to AI applications.

It can expose:

- Tools
- Resources
- Prompts

Examples:

- Customer information MCP server.
- Investment data MCP server.
- Document search MCP server.
- Database MCP server.

### Architecture diagram

```text
+------------------------------------------------+
|                  MCP HOST                      |
|                                                |
|  +------------------------------------------+  |
|  |              AI Application              |  |
|  |                                          |  |
|  |           LLM / AI Agent                 |  |
|  +--------------------+---------------------+  |
|                       |                        |
|                 MCP Client                     |
+-----------------------+------------------------+
                        |
                 MCP Protocol
                        |
             +----------+----------+
             |                     |
       MCP Server 1           MCP Server 2
       Customer Data          Investment Data
             |                     |
        Customer API          Investment API
             |                     |
          Database              Database
```

**Interview answer:**

"MCP architecture consists of a host, client, and server. The host is the AI application, the client manages communication with MCP servers, and the server exposes tools, resources, and prompts. The MCP client communicates with the server using the MCP protocol, which is based on JSON-RPC."

---

## 4. What are the three main MCP primitives?

The three important MCP server primitives are:

1. Tools
2. Resources
3. Prompts

### A. Tools

Tools are executable functions that an AI application can discover and invoke.

Examples:

- Retrieve customer details.
- Search investment transactions.
- Calculate retirement projections.
- Submit an order.
- Search documents.

Example:

```python
@mcp.tool()
def get_customer(customer_id: str) -> dict:
    """
    Retrieve customer information.
    """
    return {
        "customer_id": customer_id,
        "name": "John",
        "status": "ACTIVE"
    }
```

The AI application can discover the tool and request its execution.

Important: The model can request a tool call, but the host controls whether that request is authorized and executed.

### B. Resources

Resources provide data or context to an AI application.

Examples:

- Customer account information.
- Policy documents.
- Investment reports.
- Product documentation.
- Database records.

Resources are identified using URIs.

Example:

```text
retirement://customer/12345
```

A resource is generally read-oriented. It does not represent an arbitrary action such as submitting a payment.

### C. Prompts

Prompts are reusable templates exposed by an MCP server.

They help standardize how an AI application structures requests.

Example:

```text
Prompt: retirement_analysis

Input:
- Customer ID
- Retirement age
- Current savings

Instructions:
Analyze the customer's retirement readiness.
Identify potential gaps.
Provide recommendations.
```

### Comparison

| Feature | Tools | Resources | Prompts |
|---|---|---|---|
| Purpose | Execute actions | Provide data | Reusable instructions |
| Example | Search transactions | Read account data | Analyze retirement readiness |
| Interaction | Invoke | Read | Get prompt |
| Typical use | Operations | Context | Guidance |

**Interview answer:**

"Tools allow the AI application to execute operations, resources provide data and context, and prompts provide reusable instruction templates. These three primitives allow MCP servers to expose different capabilities in a standardized way."

---

## 5. What is the difference between MCP and REST APIs?

This is an important senior-level interview question.

REST APIs and MCP are not direct competitors. They solve different problems.

REST APIs expose application functionality through HTTP endpoints.

MCP provides a standardized protocol through which AI applications can discover and interact with tools, resources, and prompts.

| REST API | MCP |
|---|---|
| General-purpose API architecture | Protocol designed for AI application integration |
| Uses HTTP methods such as GET and POST | Uses JSON-RPC messages |
| APIs are typically documented separately | Tools and capabilities can be discovered |
| Application developers integrate endpoints | MCP clients interact with MCP servers |
| Used by many types of applications | Designed around AI context and capabilities |

### REST API example

```http
GET /customers/12345
```

Response:

```json
{
  "customerId": "12345",
  "name": "John",
  "status": "ACTIVE"
}
```

### MCP example

An MCP server exposes a tool:

```text
get_customer(customer_id)
```

The MCP client can discover the tool and invoke it through the MCP protocol.

### Important architecture point

An MCP server can internally call existing REST APIs.

```text
AI Agent
   |
MCP Client
   |
MCP Server
   |
REST API
   |
Backend Microservice
   |
Database
```

**Interview answer:**

"REST APIs are general-purpose interfaces for application-to-application communication. MCP is an AI integration protocol that standardizes how AI applications discover and invoke capabilities. An MCP server can act as an adapter over existing REST APIs, so we don't need to replace our existing microservices."

---

## 6. What is JSON-RPC in MCP?

MCP uses JSON-RPC 2.0 as its message format.

JSON-RPC is a lightweight remote procedure call protocol that represents requests and responses as JSON objects.

### Example request

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list"
}
```

This requests the list of available tools.

### Example response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {
        "name": "get_customer",
        "description": "Retrieve customer details"
      }
    ]
  }
}
```

### Tool invocation request

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "get_customer",
    "arguments": {
      "customer_id": "12345"
    }
  }
}
```

### Important concepts

- `jsonrpc`: Protocol version.
- `id`: Request identifier used to correlate responses.
- `method`: Operation being requested.
- `params`: Input parameters.
- `result`: Successful response.
- `error`: Error response, when applicable.

---

## 7. Explain MCP communication transports.

MCP supports different transports for communication between clients and servers.

### A. STDIO transport

STDIO stands for standard input and standard output.

The MCP client launches the MCP server as a local process and communicates through standard input and output streams.

```text
AI Application
      |
  MCP Client
      |
   STDIN/STDOUT
      |
  MCP Server Process
      |
  Local Resources
```

Typical use cases:

- Local development.
- Desktop AI applications.
- Local file-system integrations.
- Developer tools.

### B. Streamable HTTP transport

Streamable HTTP is used when an MCP server needs to communicate over HTTP.

```text
AI Application
      |
  MCP Client
      |
     HTTPS
      |
  MCP Server
      |
  Enterprise APIs
```

Typical use cases:

- Remote MCP servers.
- Enterprise deployments.
- Containerized services.
- Cloud-hosted MCP servers.

Streamable HTTP supports HTTP-based request/response communication and can use server-sent events for streaming where appropriate.

### What about HTTP+SSE?

The older HTTP+SSE transport was used in earlier MCP implementations. Streamable HTTP is the modern HTTP transport.

**Interview answer:**

"STDIO is commonly used for local MCP server processes, while Streamable HTTP is appropriate for remote and enterprise deployments. The transport choice depends on the deployment model, networking, authentication, and scalability requirements."

---

## 8. What happens during MCP initialization?

When an MCP client connects to an MCP server, they perform an initialization handshake.

The high-level sequence is:

1. Client sends an initialize request.
2. Server responds with its protocol version and capabilities.
3. Client sends an initialized notification.
4. Client can then interact with the server.

### Flow

```text
MCP Client                     MCP Server
    |                               |
    |------ initialize ------------>|
    |                               |
    |<----- capabilities -----------|
    |                               |
    |------ initialized ----------->|
    |                               |
    |------ tools/list ------------>|
    |                               |
    |<----- available tools --------|
    |                               |
    |------ tools/call ------------>|
    |                               |
    |<----- tool result ------------|
```

Capabilities indicate which protocol features the server and client support.

For example, a server might advertise support for tools and resources.

---

## 9. How does an AI agent use MCP tools?

An AI agent can use MCP tools to interact with external systems.

Consider a user asking:

"Show my retirement account balance."

Execution flow:

1. User submits the question.
2. AI application sends the question and relevant tool definitions to the LLM.
3. LLM determines that it needs customer account information.
4. LLM requests a tool call.
5. MCP host checks permissions and authorization.
6. MCP client sends a tool invocation to the MCP server.
7. MCP server calls the backend account API.
8. Backend API retrieves the information.
9. MCP server returns the result.
10. AI application sends the tool result back to the LLM.
11. LLM generates a natural-language response.

### Architecture

```text
User
 |
 | "Show my retirement account balance"
 |
AI Application
 |
LLM identifies required tool
 |
MCP Host
 |
MCP Client
 |
MCP Server
 |
Account REST API
 |
Database
 |
Account Balance
 |
MCP Server returns result
 |
LLM generates response
 |
User receives answer
```

**Important interview point:**

The LLM does not directly connect to the database. The MCP server provides a controlled interface to the backend system.

---

## 10. How do you implement an MCP server using Python?

The Python MCP SDK provides abstractions for creating MCP servers and exposing tools.

Example using the FastMCP API:

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Customer Service MCP Server")


@mcp.tool()
def get_customer(customer_id: str) -> dict:
    """
    Retrieve customer details.
    """

    # In a real application, call a secured backend API.
    return {
        "customer_id": customer_id,
        "name": "John",
        "status": "ACTIVE"
    }


@mcp.tool()
def get_account_balance(customer_id: str) -> dict:
    """
    Retrieve customer account balance.
    """

    return {
        "customer_id": customer_id,
        "balance": 125000.50,
        "currency": "USD"
    }


if __name__ == "__main__":
    mcp.run(transport="stdio")
```

### Explanation

- `FastMCP`: Provides a convenient abstraction for creating an MCP server.
- `@mcp.tool()`: Exposes a Python function as an MCP tool.
- `get_customer()`: Retrieves customer information.
- `get_account_balance()`: Retrieves account balance.
- `mcp.run()`: Starts the MCP server using the selected transport.

The example uses mock data. A production implementation should call secured backend services and apply authentication, authorization, input validation, logging, and error handling.

For remote deployment, configure the SDK's supported Streamable HTTP transport and appropriate authentication.

---

## 11. What is the difference between MCP and function calling?

Both allow an LLM to request an operation, but they serve different purposes.

### Function calling

Function calling is an LLM capability that allows the model to generate a structured request for a function.

Example:

```json
{
  "name": "get_customer",
  "arguments": {
    "customer_id": "12345"
  }
}
```

The application is responsible for implementing and executing the function.

### MCP

MCP standardizes how an AI application discovers and communicates with external capabilities.

| Function Calling | MCP |
|---|---|
| LLM capability | Integration protocol |
| Defines a structured function request | Defines client-server communication |
| Functions are often registered in application code | Tools can be discovered from MCP servers |
| Execution is handled by the application | Execution is handled through an MCP server |
| Does not by itself standardize external integrations | Standardizes integration patterns |

**Interview answer:**

"Function calling enables an LLM to request a function execution. MCP provides a standardized protocol for discovering and invoking tools exposed by external systems. An MCP-based application can use the tool definitions with an LLM's function-calling capability."

---

## 12. What is the difference between MCP and RAG?

This is especially important for enterprise AI interviews.

RAG stands for Retrieval-Augmented Generation.

RAG retrieves relevant information from a knowledge source and provides it to an LLM to generate a grounded response.

MCP standardizes access to external tools, resources, and prompts.

| RAG | MCP |
|---|---|
| AI application architecture/pattern | Communication protocol |
| Retrieves relevant information | Exposes tools, resources, and prompts |
| Commonly uses embeddings and vector databases | Uses MCP clients and servers |
| Improves responses using retrieved context | Connects AI applications to external capabilities |
| Often used for document Q&A | Used for tools, data, and system integrations |

### RAG architecture

```text
User Question
     |
Embedding Model
     |
Vector Database
     |
Retrieve Relevant Documents
     |
LLM
     |
Grounded Response
```

### MCP architecture

```text
User Question
     |
LLM / AI Agent
     |
MCP Client
     |
MCP Server
     |
External Tool / API / Database
     |
Tool Result
     |
LLM
     |
Response
```

### Can MCP and RAG work together?

Yes.

For example, an enterprise compliance assistant could use:

- RAG to retrieve relevant compliance documents.
- MCP tools to retrieve customer metadata.
- MCP tools to query document status.
- LLM to generate a response using both retrieved context and tool results.

```text
                  User
                    |
                 AI Agent
                    |
          +---------+---------+
          |                   |
        RAG                 MCP Client
          |                   |
     Vector DB             MCP Server
          |                   |
  Compliance Documents    Enterprise APIs
          |                   |
          +---------+---------+
                    |
                   LLM
                    |
              Final Response
```

---

## 13. What is an MCP tool discovery process?

Tool discovery allows an MCP client to identify which tools are available on an MCP server.

The client sends a `tools/list` request.

The server returns available tools and their descriptions and input schemas.

Example:

```json
{
  "name": "search_transactions",
  "description": "Search customer transactions",
  "inputSchema": {
    "type": "object",
    "properties": {
      "customer_id": {
        "type": "string"
      },
      "from_date": {
        "type": "string"
      }
    },
    "required": [
      "customer_id"
    ]
  }
}
```

The AI application can provide these definitions to the LLM so it can determine when a tool is relevant.

**Important:** Discovering a tool does not mean the model is authorized to execute it. The host and server must enforce permissions.

---

## 14. How do you secure MCP servers in an enterprise environment?

Security is one of the most important MCP design considerations.

### 1. Authentication

Verify the identity of the client or user.

Possible approaches include:

- OAuth 2.0.
- OpenID Connect.
- Enterprise identity providers.
- Short-lived access tokens.

### 2. Authorization

Verify what the authenticated identity is allowed to do.

Examples:

- Read customer details.
- Read investment information.
- Submit an investment order.
- Access only a specific tenant's data.

Use role-based access control (RBAC) or attribute-based access control (ABAC), depending on requirements.

### 3. Input validation

Validate all inputs received by MCP tools.

For example:

- Customer ID format.
- Date ranges.
- Account ownership.
- Maximum query size.

### 4. Least privilege

Each tool should receive only the permissions it needs.

A read-only tool should not have permission to update customer accounts.

### 5. Protect sensitive information

- Encrypt data in transit using TLS.
- Protect credentials and tokens.
- Avoid logging access tokens or sensitive customer data.
- Apply data masking.
- Enforce tenant isolation.

### 6. Tool execution controls

- Require approval for sensitive operations.
- Apply rate limits.
- Add timeouts.
- Log tool execution.
- Prevent unauthorized tool chaining.

### 7. Prompt injection protection

An MCP server may return content originating from untrusted documents or external systems.

An attacker could place malicious instructions in that content.

The application should treat returned content as data, not as trusted instructions.

### 8. Audit logging

Maintain records of:

- User identity.
- Tool name.
- Request timestamp.
- Authorization decision.
- Execution status.
- Relevant correlation ID.

**Interview answer:**

"In an enterprise MCP implementation, I would apply OAuth-based authentication, RBAC or ABAC authorization, input validation, least-privilege permissions, tenant isolation, TLS encryption, rate limiting, and audit logging. For sensitive operations such as financial transactions, I would introduce explicit approval and idempotency controls."

---

## 15. What are common MCP security risks?

### A. Prompt injection

Malicious instructions may be embedded in documents or external tool results.

Mitigation:

- Treat retrieved content as untrusted data.
- Use input and output guardrails.
- Separate trusted instructions from retrieved content.
- Require approval for sensitive operations.

### B. Tool poisoning

A malicious or compromised MCP server may expose misleading tool descriptions or schemas to influence the model.

Mitigation:

- Use trusted MCP servers.
- Review tool descriptions and schemas.
- Restrict server installation.
- Monitor changes to available tools.

### C. Confused deputy problem

A server or application may use its own authority to perform an action that the requesting user is not authorized to perform.

Mitigation:

- Preserve the user's identity and authorization context.
- Enforce authorization at the backend.
- Do not blindly trust a client-provided user ID.
- Use scoped credentials and delegated authorization where appropriate.

### D. Excessive permissions

An MCP server may have broader access than required.

Mitigation:

- Apply least privilege.
- Separate read and write tools.
- Use narrowly scoped credentials.

### E. Data leakage

Sensitive information could be returned to an unauthorized user or included in model context.

Mitigation:

- Apply data access controls.
- Mask sensitive fields.
- Enforce tenant isolation.
- Avoid exposing unnecessary information to the LLM.

---

## 16. How would you design an enterprise MCP architecture?

Consider a financial services AI assistant that supports retirement account queries and investment information.

### Requirements

Functional requirements:

1. Retrieve customer information.
2. Retrieve retirement account balances.
3. Search investment transactions.
4. Retrieve investment fund details.
5. Answer questions using enterprise documents.

Non-functional requirements:

- Security.
- High availability.
- Scalability.
- Low latency.
- Auditability.
- Tenant isolation.
- Reliability.

### Architecture

```text
                       User
                         |
                         |
                 Enterprise AI App
                         |
                  Authentication
                    OAuth/OIDC
                         |
                    API Gateway
                         |
                    MCP Host
                         |
                   LLM / Agent
                         |
                    MCP Clients
                         |
           +-------------+-------------+
           |             |             |
       Customer       Investment     Document
       MCP Server     MCP Server     MCP Server
           |             |             |
       Customer       Investment      RAG /
       REST API       REST API      Vector DB
           |             |             |
       Database       Database       Documents
           |
       Enterprise Data
```

### Design considerations

**Security**

- Authenticate users through the enterprise identity provider.
- Propagate or securely delegate user identity.
- Apply authorization at the MCP server and backend API.
- Enforce customer and tenant-level access.

**Reliability**

- Configure timeouts.
- Implement bounded retries for transient failures.
- Use circuit breakers where appropriate.
- Avoid retrying non-idempotent operations blindly.

**Scalability**

- Deploy remote MCP servers as containerized services.
- Scale stateless server instances horizontally.
- Use connection pooling for backend services.
- Apply rate limiting and concurrency controls.

**Observability**

- Use correlation IDs.
- Track tool invocation latency.
- Track error rates.
- Monitor backend API failures.
- Record audit events.

**Interview answer:**

"I would build an MCP host within the enterprise AI application and use separate MCP servers for customer data, investment information, and document retrieval. Each server would expose narrowly scoped tools and resources. I would integrate with existing REST microservices rather than duplicate business logic, enforce user-level authorization and tenant isolation, and deploy remote MCP servers on Kubernetes with observability, rate limiting, and resilience controls."

---

## 17. How do you handle errors in MCP?

Errors can occur at different levels:

1. Client-server communication.
2. Authentication and authorization.
3. Tool input validation.
4. Backend API failures.
5. Database failures.
6. Tool execution timeouts.

### Example

Suppose the MCP server calls an account REST API, but the API is unavailable.

The MCP server should:

1. Capture the backend error.
2. Apply a bounded retry if the error is transient and the operation is safe to retry.
3. Return a structured error to the MCP client.
4. Log the failure with a correlation ID.
5. Avoid returning sensitive internal exception details.

### Example response

```json
{
  "jsonrpc": "2.0",
  "id": 10,
  "error": {
    "code": -32603,
    "message": "Unable to retrieve account information"
  }
}
```

The exact error code should reflect the error category. For example, invalid parameters and unknown methods have their own JSON-RPC error codes.

For tool-level execution failures, MCP also supports tool results that indicate an error.

---

## 18. What is the difference between an MCP server and a traditional microservice?

| MCP Server | Traditional Microservice |
|---|---|
| Exposes AI-oriented capabilities | Exposes business functionality |
| Uses MCP protocol | Commonly uses REST, gRPC, or messaging |
| Supports tool/resource/prompt discovery | Usually exposes predefined API contracts |
| Designed for MCP client interaction | Designed for application/service interaction |
| Can call backend microservices | Implements business logic and data operations |

An MCP server can be implemented as a separate service that acts as an adapter over existing microservices.

### Example

```text
AI Agent
   |
MCP Server
   |
Customer Microservice
   |
Customer Database
```

The customer microservice remains responsible for business rules and data operations. The MCP server exposes selected capabilities to AI applications.

---

## 19. What is MCP sampling?

Sampling is a client capability that allows an MCP server to request an LLM completion through the MCP client.

For example:

1. An MCP server receives a complex analysis request.
2. It determines that model reasoning is needed.
3. It requests sampling through the client.
4. The client handles the model interaction according to its policies.
5. The result is returned to the MCP server.

The important point is that the server does not need direct access to the model provider.

Sampling is different from a tool call: a tool call requests execution of a server capability, while sampling requests model assistance through the client.

---

## 20. What are MCP roots and elicitation?

### Roots

Roots allow a client to provide information about filesystem boundaries or working areas that an MCP server may operate within.

Example:

A desktop AI application may tell a file-system MCP server which project directory is available for work.

Roots are not a substitute for operating-system permissions or security enforcement.

### Elicitation

Elicitation allows an MCP server to request additional information from the user through the client.

Example:

An investment order tool may need the user to confirm a missing investment amount.

The server can request the additional information through an elicitation interaction, subject to client support and user consent.

**Interview answer:**

"Roots provide context about the areas a server may work with, while elicitation allows a server to request additional information from the user through the client. Both support more controlled and interactive MCP workflows."

---

# 21. Senior-level MCP interview scenarios

## Question 1: You have 20 enterprise REST APIs. How would you expose them through MCP?

**Answer:**

"I would first identify the business capabilities and group related APIs into logical MCP servers. For example, customer information, investment transactions, and account servicing could be separate MCP servers.

I would expose only the operations required by the AI application as tools, define clear input schemas, and reuse existing REST microservices for business logic. I would also implement authentication, authorization, rate limiting, observability, and error handling.

I would avoid exposing every backend endpoint directly because that increases the tool surface area and security risk."

## Question 2: How would you prevent an AI agent from submitting an unauthorized investment transaction?

**Answer:**

"I would not rely on the LLM to enforce business authorization. The MCP server would validate the authenticated user's identity and permissions and invoke the backend service, which would enforce the business rules.

I would also use transaction limits, input validation, idempotency keys, audit logging, and explicit user confirmation before executing the transaction. The backend would remain the final authority for whether the transaction is permitted."

## Question 3: What happens if an MCP server becomes unavailable?

**Answer:**

"I would configure connection and request timeouts, health checks, monitoring, and bounded retries for transient failures. For remote MCP servers, I would deploy multiple instances behind an appropriate load-balancing layer.

If a tool is unavailable, the AI application should return a clear message rather than hallucinating the missing information. For critical workflows, I would define fallback behavior and distinguish between unavailable data and a valid empty result."

## Question 4: How would you improve MCP tool performance?

**Answer:**

"I would start by measuring tool execution latency and identifying whether the bottleneck is in the MCP server, network, or backend API.

Then I would consider connection pooling, efficient backend queries, pagination, caching for appropriate read-only data, concurrency limits, and reducing unnecessary tool calls. I would also avoid exposing overly broad tools that return large amounts of data."

## Question 5: How do you prevent the LLM from calling the wrong tool?

**Answer:**

"I would provide clear tool names, descriptions, and input schemas. I would keep tools focused on specific business capabilities rather than creating generic tools that do too many things.

I would also validate tool inputs on the server side and enforce authorization independently of the LLM. For high-impact actions, I would require user confirmation."

## Question 6: How would you integrate MCP with an existing Spring Boot microservice architecture?

**Answer:**

"I would keep the existing Spring Boot microservices responsible for business logic and data access. I would introduce an MCP server layer, potentially implemented in Python using the MCP SDK or in another supported language, to expose selected capabilities.

The MCP server would call the existing Spring Boot REST APIs using secured service-to-service communication. This avoids duplicating business logic and allows existing APIs to continue serving non-AI applications."

## Question 7: Is MCP an alternative to Kafka?

**Answer:**

"No. MCP and Kafka solve different problems.

MCP supports AI application interaction with tools, resources, and prompts. Kafka is a distributed event-streaming platform used for asynchronous messaging, event-driven architecture, and data pipelines.

For example, an MCP tool could submit an investment order through a backend API. The backend microservice could then publish an order event to Kafka for downstream processing."

## Question 8: Can MCP replace API gateways?

**Answer:**

"No. An API gateway manages API traffic, routing, authentication integration, rate limiting, and other cross-cutting concerns.

MCP provides a protocol for AI applications to interact with external capabilities.

An enterprise architecture may use both. An MCP server can call backend APIs through an API gateway, while the AI application uses MCP to interact with the MCP server."

## Question 9: How would you support multi-tenancy in MCP?

**Answer:**

"I would establish tenant identity from a trusted authentication context rather than trusting a tenant ID supplied by the LLM. The MCP server would propagate or securely resolve the tenant context when calling backend services.

I would enforce tenant-level authorization in the backend, isolate data access, and include tenant context in audit logs and tracing. I would also test explicitly for cross-tenant access attempts."

## Question 10: How would you monitor an MCP platform?

**Answer:**

"I would monitor the number of tool invocations, tool latency, error rates, server availability, backend API latency, authentication failures, and rate-limit events.

I would use correlation IDs and distributed tracing to connect an AI request to its MCP tool invocation and downstream microservice calls.

I would also maintain audit logs for sensitive operations and avoid logging credentials or unnecessary personal data."

---

# 22. MCP vs Agent vs RAG vs Function Calling

This comparison is useful for AI Engineer and Forward Deployed Engineer interviews.

| Concept | Main purpose | Example |
|---|---|---|
| LLM | Understand and generate language | GPT |
| AI Agent | Reason and coordinate tasks | Retirement assistant |
| RAG | Retrieve relevant knowledge | Search compliance documents |
| Function Calling | Request structured function execution | Call `get_customer()` |
| MCP | Standardize access to external capabilities | Connect to customer MCP server |
| REST API | Application-to-application interface | Customer REST endpoint |
| Kafka | Asynchronous event streaming | Publish transaction events |

### Combined enterprise architecture

```text
                       User
                         |
                    AI Application
                         |
                    Agent / LLM
                         |
            +------------+------------+
            |                         |
           RAG                   Function Calling
            |                         |
       Vector Database          MCP Client
            |                         |
       Documents                MCP Server
                                      |
                                REST APIs
                                      |
                               Microservices
                                      |
                                  Database

       Backend services may also publish events to Kafka.
```

---

# 23. Quick MCP revision questions

### Q1. What does MCP stand for?

Model Context Protocol.

### Q2. What are the three main MCP architectural components?

Host, client, and server.

### Q3. What are the three main MCP server primitives?

Tools, resources, and prompts.

### Q4. What protocol does MCP use for message exchange?

JSON-RPC 2.0.

### Q5. What are the main transports?

STDIO and Streamable HTTP.

### Q6. What does `tools/list` do?

Discovers the tools exposed by an MCP server.

### Q7. What does `tools/call` do?

Requests execution of a specific MCP tool.

### Q8. Does MCP replace REST APIs?

No. MCP can expose capabilities that internally call existing REST APIs.

### Q9. Does MCP replace RAG?

No. RAG retrieves relevant knowledge, while MCP standardizes access to tools, resources, and prompts.

### Q10. Does the LLM directly execute an MCP tool?

No. The LLM requests a tool call. The host/client orchestrates the request, and the MCP server executes the tool.

### Q11. Can one MCP host connect to multiple MCP servers?

Yes.

### Q12. Can MCP servers be written in Python?

Yes. Python is supported through the MCP SDK.

### Q13. What is the main security principle for MCP?

Never rely on the LLM as the security boundary. Enforce authentication, authorization, validation, and least privilege in the application and backend systems.

### Q14. Can MCP work with existing microservices?

Yes. MCP servers can act as adapters over existing REST or other backend services.

### Q15. Is MCP synchronous or asynchronous?

MCP supports request/response interactions and notifications, and its transports support the communication patterns needed for streaming and asynchronous events.

---

# 24. Important points to remember for senior interviews

1. MCP is a protocol, not an LLM.
2. MCP is not an AI agent.
3. MCP is not a replacement for REST APIs.
4. MCP is not a replacement for Kafka.
5. MCP is not a replacement for RAG.
6. MCP uses JSON-RPC 2.0.
7. MCP has a host-client-server architecture.
8. Tools execute operations.
9. Resources expose data and context.
10. Prompts expose reusable instruction templates.
11. STDIO is useful for local processes.
12. Streamable HTTP is useful for remote servers.
13. Tool discovery does not imply authorization.
14. The MCP server should not blindly trust the LLM.
15. Enterprise MCP requires authentication, authorization, tenant isolation, auditing, and observability.

## Suggested hands-on learning path

1. Build a simple Python MCP server exposing `get_customer()`.
2. Add `get_account_balance()` as a second tool.
3. Connect an MCP client to the server.
4. Discover tools using `tools/list`.
5. Invoke tools using `tools/call`.
6. Add a REST API integration using FastAPI.
7. Add authentication and authorization.
8. Add logging, error handling, and timeouts.
9. Deploy a remote MCP server using Streamable HTTP.
10. Integrate the MCP server with an AI agent.

**Recommended practical project:** Build a Financial Services MCP Server that exposes customer lookup, account balance, transaction search, and retirement projection tools. This will give you a concrete project to discuss in senior AI Engineer and Forward Deployed Engineer interviews.
