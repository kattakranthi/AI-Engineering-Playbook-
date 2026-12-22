# Day 01 – Agentic AI Coordination
## Use Case: Multi-Agent Financial Research Assistant

**Domain:** Financial Services  
**Difficulty:** Intermediate  
**Concepts:** Multi-Agent Systems, Orchestration, Coordination, RAG, MCP, Human-in-the-Loop

---

# 1. Business Problem

An investment firm has 500 financial analysts.

Analysts need to research companies before making investment decisions.

Currently, they manually:

- Read annual reports.
- Review financial statements.
- Analyze revenue and profit trends.
- Identify financial risks.
- Compare competitors.
- Prepare investment research reports.

The firm wants to automate this workflow using Agentic AI.

Instead of using one LLM to perform every task, we will design a multi-agent system where specialized agents collaborate to complete the research.

# 2. What is Agentic AI Coordination?

Agentic AI coordination is the process of managing multiple specialized AI agents so they can collaborate to accomplish a business objective.

Each agent has a specific responsibility.

A coordination mechanism manages:

- Task assignment.
- Agent execution.
- Communication.
- Context sharing.
- Result aggregation.
- Error handling.
- Workflow completion.

For example:

A financial research assistant may have:

1. Research Agent.
2. Financial Analysis Agent.
3. Risk Analysis Agent.
4. Competitor Comparison Agent.
5. Report Generation Agent.

An orchestrator coordinates all these agents.

# 3. High-Level Multi-Agent Architecture

```text
                ANALYST
                   |
                   v
              FASTAPI API
                   |
                   v
             INPUT GUARDRAIL
                   |
                   v
            ORCHESTRATOR AGENT
                   |
        +----------+-----------+
        |          |           |
        v          v           v
    RESEARCH    FINANCIAL    RISK
     AGENT      ANALYSIS     AGENT
        |          AGENT       |
        |          |           |
        +----------+-----------+
                   |
                   v
          COMPETITOR AGENT
                   |
                   v
          REPORT GENERATION
                   AGENT
                   |
                   v
             OUTPUT VALIDATION
                   |
                   v
             FINAL RESPONSE
                   |
                   v
                ANALYST
```

# 4. Responsibilities of Each Agent

## Agent 1: Orchestrator Agent

The orchestrator is responsible for coordinating the workflow.

Responsibilities:

- Understand the analyst's request.
- Break the request into smaller tasks.
- Decide which agents should execute.
- Manage dependencies.
- Collect agent responses.
- Handle failures.
- Combine results.

Example:

User asks:

"Analyze Apple's financial performance and compare it with Microsoft."

The orchestrator creates tasks:

1. Retrieve Apple's financial reports.
2. Retrieve Microsoft's financial reports.
3. Analyze financial performance.
4. Identify financial risks.
5. Compare the companies.
6. Generate the final report.

## Agent 2: Research Agent

Responsibilities:

- Search annual reports.
- Retrieve relevant financial documents.
- Extract revenue and profit information.
- Retrieve supporting references.

Technology:

- RAG.
- Vector database.
- Embedding models.
- Hybrid search.

## Agent 3: Financial Analysis Agent

Responsibilities:

- Calculate revenue growth.
- Analyze profit margins.
- Compare operating income.
- Analyze financial trends.

Example:

Revenue growth:

Revenue Growth = ((Current Revenue - Previous Revenue) / Previous Revenue) * 100

The agent should use deterministic Python calculations for numerical financial metrics rather than asking an LLM to perform all calculations.

## Agent 4: Risk Analysis Agent

Responsibilities:

- Identify financial risks.
- Analyze debt levels.
- Identify regulatory risks.
- Review risk disclosures.
- Identify significant changes between annual reports.

The agent should provide supporting document references for its findings.

## Agent 5: Competitor Comparison Agent

Responsibilities:

- Compare companies.
- Compare revenue growth.
- Compare operating margins.
- Compare financial performance.
- Identify strengths and weaknesses.

## Agent 6: Report Generation Agent

Responsibilities:

- Collect outputs from other agents.
- Generate an executive summary.
- Organize findings.
- Add source citations.
- Format the final research report.

# 5. Agent Coordination Patterns

There are several ways to coordinate agents.

## Pattern 1: Sequential Coordination

Agents execute one after another.

```text
Orchestrator
     |
     v
Research Agent
     |
     v
Financial Analysis Agent
     |
     v
Risk Analysis Agent
     |
     v
Report Agent
     |
     v
Final Response
```

Use case:

Financial research where the analysis depends on retrieved financial documents.

Advantages:

- Easy to understand.
- Easy to debug.
- Clear execution order.

Disadvantages:

- Higher total execution time.
- A failure in one stage can block subsequent stages.

## Pattern 2: Parallel Coordination

Multiple independent agents execute simultaneously.

```text
                ORCHESTRATOR
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Research   Financial    Risk
        Agent     Analysis    Agent
          |          |          |
          +----------+----------+
                     |
                     v
                  REPORT
                   AGENT
                     |
                     v
                FINAL OUTPUT
```

Use case:

Retrieve company information, financial metrics, and risk disclosures independently.

Advantages:

- Reduced latency.
- Independent execution.
- Better utilization of resources.

Disadvantages:

- More complex error handling.
- Requires synchronization.
- Agents may return conflicting results.

## Pattern 3: Hierarchical Coordination

A supervisor agent delegates tasks to specialized agents.

```text
             SUPERVISOR AGENT
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Research  Financial   Risk
       Manager   Manager    Manager
          |         |         |
          v         v         v
       Search    Calculation Document
       Tools       Tools    Analysis
          |         |         |
          +---------+---------+
                    |
                    v
              SUPERVISOR
                    |
                    v
              FINAL REPORT
```

Use case:

Large enterprise workflows with multiple specialized teams of agents.

Advantages:

- Centralized coordination.
- Clear responsibilities.
- Supports complex workflows.

Disadvantages:

- Supervisor can become a bottleneck.
- More complex state management.

## Pattern 4: Handoff Coordination

One agent transfers control to another agent when a specialized task is required.

Example:

Research Agent discovers that a financial calculation is required and hands off the task to the Financial Analysis Agent.

Use case:

Customer support, financial research, and specialized workflows.

# 6. How Do Agents Communicate?

Agents can exchange information using:

1. Shared workflow state.
2. Structured JSON outputs.
3. Message queues.
4. Tool calls.
5. Agent handoffs.

Example structured output:

```json
{
  "agent": "financial_analysis_agent",
  "company": "Apple",
  "metrics": {
    "revenue_growth": 8.2,
    "operating_margin": 31.5
  },
  "source_documents": [
    "Apple_Annual_Report_2025.pdf"
  ],
  "status": "completed"
}
```

Structured outputs make it easier for the orchestrator to validate and aggregate results.

# 7. Agent Memory

Memory allows an agentic application to maintain useful information across workflow steps or conversations.

## Short-term memory

Stores information during the current workflow.

Example:

- Current analyst question.
- Retrieved documents.
- Agent outputs.
- Current workflow status.

## Long-term memory

Stores information that may be reused across conversations.

Example:

- Analyst preferences.
- Previously approved research context.
- Historical research summaries.

Important:

Long-term memory must respect access controls, retention requirements, and confidentiality policies.

Do not store confidential information without appropriate authorization.

# 8. MCP in Agentic AI

MCP stands for Model Context Protocol.

It provides a standardized way for AI applications to connect with external tools and data sources.

For example:

The Research Agent can use MCP tools to:

- Search financial documents.
- Retrieve annual reports.
- Query a financial database.
- Access approved market data APIs.

Architecture:

```text
             ORCHESTRATOR
                  |
                  v
             RESEARCH AGENT
                  |
                  v
              MCP CLIENT
                  |
                  v
              MCP SERVER
                  |
         +--------+--------+
         |        |        |
         v        v        v
       Search   Financial  Document
        Tool     API       Retrieval
```

Important distinction:

MCP standardizes how tools and resources are exposed. It does not itself coordinate agents or guarantee that a tool call is authorized.

The application must enforce authentication and authorization.

# 9. Python Implementation – Simple Agent Coordination

Here is a simplified sequential agent coordination example.

```python
class ResearchAgent:

    def run(self, company):
        return {
            "company": company,
            "revenue": 1000,
            "profit": 200
        }


class FinancialAnalysisAgent:

    def run(self, research_data):

        revenue = research_data["revenue"]
        profit = research_data["profit"]

        margin = (profit / revenue) * 100

        return {
            "profit_margin": margin
        }


class RiskAnalysisAgent:

    def run(self, company):
        return {
            "company": company,
            "risks": [
                "Market risk",
                "Regulatory risk"
            ]
        }


class Orchestrator:

    def __init__(self):

        self.research_agent = ResearchAgent()
        self.financial_agent = FinancialAnalysisAgent()
        self.risk_agent = RiskAnalysisAgent()

    def execute(self, company):

        research = self.research_agent.run(company)

        financial = self.financial_agent.run(research)

        risk = self.risk_agent.run(company)

        return {
            "research": research,
            "financial": financial,
            "risk": risk
        }


orchestrator = Orchestrator()

result = orchestrator.execute("Apple")

print(result)
```

This demonstrates the basic coordination pattern.

In production, agents would use LLMs, tools, structured outputs, workflow state, error handling, and access controls.

# 10. Parallel Agent Execution Using Asyncio

Independent agents can execute concurrently.

```python
import asyncio


async def research_agent():
    await asyncio.sleep(2)
    return {"research": "Financial documents retrieved"}


async def financial_agent():
    await asyncio.sleep(3)
    return {"financial": "Financial metrics calculated"}


async def risk_agent():
    await asyncio.sleep(2)
    return {"risk": "Risk analysis completed"}


async def orchestrator():

    results = await asyncio.gather(
        research_agent(),
        financial_agent(),
        risk_agent()
    )

    return results


async def main():

    result = await orchestrator()

    print(result)


asyncio.run(main())
```

Expected execution time: approximately 3 seconds, rather than 7 seconds sequentially.

This assumes the agents perform independent asynchronous operations and the waits represent I/O.

# 11. Agentic AI Frameworks

Common frameworks include:

| Framework | Purpose |
|---|---|
| LangGraph | Stateful agent workflows and orchestration |
| CrewAI | Role-based multi-agent collaboration |
| AutoGen | Multi-agent conversation and coordination |
| Semantic Kernel | Enterprise AI orchestration and integration |
| OpenAI Agents SDK | Agent workflows, tools, and handoffs |

LangGraph is particularly useful when you need explicit workflow state, conditional routing, retries, and human approval.

# 12. Enterprise Considerations

When implementing multi-agent systems in financial services:

### Security

- OAuth2/OIDC.
- JWT validation.
- RBAC/ABAC.
- Tool-level authorization.
- Tenant isolation.

### Reliability

- Retries.
- Timeouts.
- Circuit breakers.
- Agent execution limits.
- Failure recovery.

### Observability

- Agent execution traces.
- LLM latency.
- Token consumption.
- Tool failures.
- Workflow completion rates.

### Governance

- Approved model inventory.
- Prompt versioning.
- Human approvals.
- Audit trails.
- Source citations.

### Cost Optimization

- Avoid unnecessary agent calls.
- Use smaller models for simpler tasks.
- Cache reusable retrieval results.
- Limit agent iterations.
- Set token and execution budgets.

# 13. Senior FDE Interview Questions

### Q1. What is the difference between a single-agent and multi-agent system?

A single-agent system uses one agent to handle the workflow, potentially using multiple tools.

A multi-agent system distributes responsibilities across specialized agents.

Multi-agent architecture is useful when tasks require distinct capabilities, independent execution, or specialized reasoning.

### Q2. How does an orchestrator coordinate agents?

The orchestrator receives the request, breaks it into tasks, assigns tasks to agents, manages execution dependencies, collects structured outputs, and generates the final result.

### Q3. When would you use sequential versus parallel agents?

I would use sequential execution when one agent depends on the output of another.

I would use parallel execution when tasks are independent and can run simultaneously.

### Q4. How do you handle agent failure?

I would implement timeouts, bounded retries, error handling, and fallback strategies.

I would also track each agent's execution status so the orchestrator can determine whether to retry, skip, or terminate the workflow.

### Q5. How do you prevent agents from executing unauthorized tools?

I would implement deterministic authorization outside the LLM.

Every tool invocation would validate the user's identity, permissions, tenant, and requested operation before execution.

### Q6. What is the difference between an orchestrator and an agent?

An agent performs a specialized task using its instructions, model, and tools.

An orchestrator coordinates the workflow, manages dependencies, and controls the execution of agents.

An orchestrator can itself be implemented using an LLM-powered supervisor agent or deterministic workflow logic.

### Q7. Why not use one LLM for everything?

A single LLM may be sufficient for simple workflows.

However, complex workflows benefit from specialized agents because responsibilities can be separated, independently evaluated, and executed in parallel where appropriate.

Multi-agent systems also introduce additional latency, cost, and coordination complexity, so they should only be used when the business problem justifies them.

---

# 14. Key Takeaways

1. Agentic AI uses agents to accomplish tasks autonomously within defined boundaries.
2. Orchestration coordinates agent execution.
3. Sequential coordination handles dependent tasks.
4. Parallel coordination improves latency for independent tasks.
5. Hierarchical coordination uses supervisor agents.
6. MCP connects agents to external tools and data.
7. Memory maintains workflow or conversation context.
8. Guardrails and deterministic authorization protect enterprise systems.
9. Observability and audit trails are essential for production.

**Architectural principle:** Use specialized agents for distinct business responsibilities, and use an orchestrator to control the workflow, state, permissions, and final outcome.
