# LangChain and LangGraph – Agentic AI Frameworks
## State Management, Workflows, Code Examples and Interview Questions

**Level:** Senior / Principal AI Engineer  
**Domain:** Enterprise AI / Agentic AI  
**Frameworks:** LangChain, LangGraph  
**Language:** Python

---

# 1. What is LangChain?

LangChain is a framework for developing applications powered by LLMs.

It provides abstractions and integrations for:

- Connecting to LLMs.
- Prompt templates.
- Structured output.
- Tool calling.
- Document loaders.
- Text splitting.
- Embeddings.
- Vector databases.
- Retrieval-Augmented Generation (RAG).
- Chains and runnable workflows.

### Example use cases

1. Enterprise RAG chatbot.
2. Financial document summarization.
3. Customer support chatbot.
4. Document classification.
5. AI-powered search.

### Basic LangChain example

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    model="gpt-4.1",
    temperature=0
)

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a financial research assistant."),
    ("human", "Explain {topic}")
])

chain = prompt | llm

response = chain.invoke({
    "topic": "Revenue growth"
})

print(response.content)
```

### Explanation

1. ChatOpenAI initializes the LLM.
2. ChatPromptTemplate defines the instructions.
3. The topic is passed as an input variable.
4. The pipe operator connects the prompt and LLM.
5. invoke() executes the chain.
6. The model generates a response.

---

# 2. What is LangGraph?

LangGraph is a framework for building stateful, multi-step, and potentially multi-agent workflows.

It provides:

- State management.
- Nodes.
- Edges.
- Conditional routing.
- Checkpointing.
- Persistence.
- Human-in-the-loop.
- Parallel execution.
- Workflow recovery.

LangGraph is particularly useful for enterprise agentic applications where workflows require explicit control and state management.

### Example use cases

- Multi-agent financial research.
- Insurance claims processing.
- Loan approval workflows.
- Compliance document review.
- Enterprise customer support.

# 3. LangChain vs LangGraph

| Feature | LangChain | LangGraph |
|---|---|---|
| Primary purpose | LLM application components | Stateful workflow orchestration |
| Chains | Yes | Workflows represented as graphs |
| State management | Runnable inputs and outputs | Explicit shared workflow state |
| Conditional routing | Runnable branching | Conditional edges |
| Multi-agent workflows | Supported through integrations | Explicit orchestration patterns |
| Persistence | Integration-dependent | Checkpointing |
| Human approval | Can be implemented | Supports interrupt-based workflows |
| Cyclic workflows | Not its primary abstraction | Native graph cycles |

**Interview answer:**

I would use LangChain for LLM integrations, prompts, retrieval, and tool interfaces. I would use LangGraph when I need stateful workflows, conditional routing, multi-agent coordination, and human approval.

They are complementary rather than mutually exclusive.

---

# 4. Understanding State in LangGraph

State is the shared information maintained and passed between nodes during workflow execution.

Think of state as a shared data structure containing the current workflow information.

For example, in a financial research assistant, state can contain:

- User question.
- Retrieved documents.
- Financial analysis.
- Risk analysis.
- Final answer.
- Workflow status.

### State example

```python
from typing import TypedDict, List

class ResearchState(TypedDict):

    question: str

    documents: List[str]

    financial_analysis: str

    risk_analysis: str

    final_answer: str
```

This defines the structure of the workflow state.

Each node receives the state and returns updates to it.

Important: Nodes normally return partial state updates rather than mutating the entire state.

# 5. What are Nodes?

A node is an individual function that performs a specific task in a LangGraph workflow.

Examples:

- Research node.
- Retrieval node.
- Financial analysis node.
- Risk analysis node.
- Report generation node.

Example:

```python
def research_node(state):

    question = state["question"]

    documents = [
        "Apple annual report",
        "Apple financial statement"
    ]

    return {
        "documents": documents
    }
```

The node reads the question and returns retrieved documents as a state update.

# 6. What are Edges?

Edges define the execution flow between nodes.

Example:

```text
START
  |
  v
Research Node
  |
  v
Financial Analysis Node
  |
  v
Risk Analysis Node
  |
  v
Report Generation Node
  |
  v
 END
```

A normal edge executes the next node in the defined workflow.

# 7. What are Conditional Edges?

Conditional edges determine which node should execute next based on the current state.

Example:

```text
              START
                |
                v
          Research Agent
                |
                v
          Evaluate Results
                |
          +-----+-----+
          |           |
       Relevant    Not Relevant
          |           |
          v           v
       Generate    Retrieve Again
        Report         |
          |            |
          v            +----> Evaluate
         END
```

Code:

```python
def route_research(state):

    if state["documents"]:
        return "analyze"

    return "retrieve_again"
```

The router evaluates the state and chooses the next node.

# 8. Complete LangGraph Example – Financial Research Assistant

### Business scenario

An analyst asks:

"Analyze Apple's financial performance and identify financial risks."

We will build a workflow with:

1. Research Agent.
2. Financial Analysis Agent.
3. Risk Analysis Agent.
4. Report Generation Agent.

### Step 1: Install dependencies

```bash
pip install langgraph langchain langchain-openai
```

### Step 2: Define state

```python
from typing import TypedDict, List

class ResearchState(TypedDict):

    question: str

    documents: List[str]

    financial_analysis: str

    risk_analysis: str

    final_report: str
```

### Step 3: Create nodes

```python
def research_agent(state):

    print("Research Agent executing")

    documents = [
        "Apple revenue increased during the year.",
        "Apple annual report contains financial disclosures."
    ]

    return {
        "documents": documents
    }


def financial_analysis_agent(state):

    print("Financial Analysis Agent executing")

    documents = state["documents"]

    analysis = (
        "Financial analysis based on retrieved documents: "
        + str(documents)
    )

    return {
        "financial_analysis": analysis
    }


def risk_analysis_agent(state):

    print("Risk Analysis Agent executing")

    analysis = (
        "Potential risks include market competition "
        "and regulatory exposure."
    )

    return {
        "risk_analysis": analysis
    }


def report_agent(state):

    print("Report Generation Agent executing")

    report = f"""
    Financial Analysis:
    {state['financial_analysis']}

    Risk Analysis:
    {state['risk_analysis']}
    """

    return {
        "final_report": report
    }
```

### Step 4: Build the graph

```python
from langgraph.graph import StateGraph, START, END

workflow = StateGraph(ResearchState)

workflow.add_node("research", research_agent)

workflow.add_node(
    "financial_analysis",
    financial_analysis_agent
)

workflow.add_node(
    "risk_analysis",
    risk_analysis_agent
)

workflow.add_node("report", report_agent)

workflow.add_edge(START, "research")

workflow.add_edge(
    "research",
    "financial_analysis"
)

workflow.add_edge(
    "financial_analysis",
    "risk_analysis"
)

workflow.add_edge(
    "risk_analysis",
    "report"
)

workflow.add_edge("report", END)

app = workflow.compile()
```

### Step 5: Execute the graph

```python
initial_state = {
    "question": "Analyze Apple's financial performance",
    "documents": [],
    "financial_analysis": "",
    "risk_analysis": "",
    "final_report": ""
}

result = app.invoke(initial_state)

print(result["final_report"])
```

This example demonstrates sequential workflow execution.

The agent functions currently use sample data. In production, they would use retrieval tools, LLMs, and approved financial data sources.

---

# 9. Parallel Agent Execution in LangGraph

### Business scenario

An investment analyst asks:

"Analyze Apple's financial performance, identify risks, and compare competitors."

The financial analysis and risk analysis can execute independently after document retrieval.

Architecture:

```text
              START
                |
                v
             RESEARCH
                |
         +------+------+
         |             |
         v             v
     FINANCIAL       RISK
     ANALYSIS       ANALYSIS
         |             |
         +------+------+
                |
                v
              REPORT
                |
                v
               END
```

Code:

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END

class State(TypedDict):

    documents: list

    financial_analysis: str

    risk_analysis: str

    report: str


def research(state):

    return {
        "documents": [
            "Annual report",
            "Financial statements"
        ]
    }


def financial_analysis(state):

    return {
        "financial_analysis": "Revenue and profit analysis"
    }


def risk_analysis(state):

    return {
        "risk_analysis": "Market and regulatory risk analysis"
    }


def generate_report(state):

    return {
        "report": (
            state["financial_analysis"]
            + " | "
            + state["risk_analysis"]
        )
    }


graph = StateGraph(State)

graph.add_node("research", research)

graph.add_node(
    "financial_analysis",
    financial_analysis
)

graph.add_node("risk_analysis", risk_analysis)

graph.add_node("report", generate_report)

graph.add_edge(START, "research")

graph.add_edge(
    "research",
    "financial_analysis"
)

graph.add_edge(
    "research",
    "risk_analysis"
)

graph.add_edge(
    "financial_analysis",
    "report"
)

graph.add_edge(
    "risk_analysis",
    "report"
)

graph.add_edge("report", END)

app = graph.compile()

result = app.invoke({
    "documents": [],
    "financial_analysis": "",
    "risk_analysis": "",
    "report": ""
})

print(result["report"])
```

**Important:** LangGraph executes the two analysis branches in the same graph superstep when both are ready. For concurrent updates to the same state field, define an appropriate reducer. Here, each branch updates a different field.

---

# 10. What is a Reducer in LangGraph?

A reducer defines how updates from multiple nodes are combined into a state field.

This is particularly important when parallel nodes update the same state key.

Example:

```python
import operator
from typing import Annotated
from typing_extensions import TypedDict

class State(TypedDict):

    results: Annotated[list, operator.add]
```

If one node returns:

```python
{"results": ["Financial analysis"]}
```

And another returns:

```python
{"results": ["Risk analysis"]}
```

The reducer combines the updates into:

```python
[
    "Financial analysis",
    "Risk analysis"
]
```

Without an appropriate reducer, concurrent updates to the same state key can result in an update conflict.

---

# 11. What is Checkpointing?

Checkpointing allows LangGraph to save workflow state at execution checkpoints.

It is useful for:

- Workflow recovery.
- Long-running processes.
- Human approval.
- Resuming interrupted workflows.
- Maintaining conversation state.

Example:

```python
from langgraph.checkpoint.memory import InMemorySaver

checkpointer = InMemorySaver()

app = workflow.compile(
    checkpointer=checkpointer
)

config = {
    "configurable": {
        "thread_id": "research-001"
    }
}

result = app.invoke(
    initial_state,
    config=config
)
```

The thread_id identifies the workflow conversation or execution history associated with the checkpoint.

In production, use a persistent checkpointer supported by the chosen LangGraph version and deployment environment.

Important distinction:

- State represents the current workflow information.
- Checkpointing persists workflow state.
- Thread ID identifies the checkpointed execution thread.
- Memory is a broader concept involving information retained and reused across interactions.

# 12. Human-in-the-Loop Using LangGraph

### Business scenario

An AI agent reviews financial compliance documents.

If the agent identifies a high-risk document, a compliance officer must approve it before the workflow continues.

Workflow:

```text
           START
              |
              v
        Document Review
              |
              v
        Risk Assessment
              |
              v
        Human Approval
              |
        +-----+-----+
        |           |
      Approve     Reject
        |           |
        v           v
     Publish      Stop
        |
        v
       END
```

Example using interrupt:

```python
from langgraph.types import interrupt, Command

def approval_node(state):

    decision = interrupt({
        "message": "Compliance approval required",
        "document": state["document"]
    })

    return {
        "approval_status": decision
    }
```

To resume after a human decision:

```python
result = app.invoke(
    Command(resume="approved"),
    config=config
)
```

The graph must be compiled with a checkpointer, and the same thread ID must be used when resuming.

For a real system, validate the approval identity and decision outside the LLM.

---

# 13. What is Agent Memory?

Agent memory allows an AI application to retain information.

### Short-term memory

Maintains information during a conversation or workflow.

Example:

- Current question.
- Retrieved documents.
- Previous agent results.
- Current workflow status.

LangGraph state and checkpointing can support this.

### Long-term memory

Stores information across conversations or workflow executions.

Example:

- Analyst preferences.
- Previously approved research context.
- Reusable business knowledge.

Long-term memory can use databases or vector stores.

Important: Do not confuse checkpointing with long-term semantic memory. They solve different problems.

---

# 14. Real-World Use Case – Insurance Claims Processing

### Business problem

An insurance company receives thousands of claims every day.

The company wants to automate document processing and initial claim assessment.

### Multi-agent workflow

```text
             CUSTOMER CLAIM
                    |
                    v
              ORCHESTRATOR
                    |
                    v
             DOCUMENT AGENT
                    |
                    v
            POLICY VALIDATION
                    |
                    v
              FRAUD ANALYSIS
                    |
                    v
             CLAIM ASSESSMENT
                    |
                    v
             HUMAN APPROVAL
                    |
              +-----+-----+
              |           |
           Approved     Rejected
              |           |
              v           v
          PROCESS      NOTIFY
           CLAIM       CUSTOMER
              |
              v
             END
```

### Agent responsibilities

| Agent | Responsibility |
|---|---|
| Document Agent | Extract information from claim documents |
| Policy Agent | Check policy coverage |
| Fraud Agent | Identify suspicious patterns |
| Assessment Agent | Calculate claim eligibility |
| Supervisor Agent | Coordinate workflow |
| Human Reviewer | Approve high-risk claims |

### Why LangGraph?

- Stateful workflows.
- Conditional routing.
- Agent coordination.
- Human approval.
- Workflow recovery.
- Auditability.

---

# 15. LangGraph Interview Questions

### Q1. What is state in LangGraph?

State is the shared data structure that holds information during workflow execution.

Each node reads the existing state and returns updates that become available to subsequent nodes.

### Q2. What is the difference between a node and an edge?

A node performs a task.

An edge defines the execution path between nodes.

### Q3. What is a conditional edge?

A conditional edge selects the next node based on a routing function and current workflow state.

### Q4. What is a reducer?

A reducer determines how multiple state updates are combined, particularly when parallel nodes update the same state field.

### Q5. What is checkpointing?

Checkpointing persists workflow state at execution checkpoints so a workflow can be resumed or recovered.

### Q6. What is the difference between LangChain and LangGraph?

LangChain provides components for building LLM applications, including prompts, models, tools, and retrieval.

LangGraph provides stateful graph-based orchestration for workflows that may include cycles, conditional routing, parallel execution, and human approval.

### Q7. How do you handle failures in LangGraph?

I would use retries for transient failures, timeouts, error handling, and checkpointing.

For long-running workflows, checkpointing allows execution to resume from a saved state rather than restarting the entire process.

### Q8. When would you use parallel execution?

When tasks are independent.

For example, financial analysis and risk analysis can run concurrently after the research documents are retrieved.

### Q9. What is the difference between state and memory?

State represents information available within a workflow execution.

Memory represents information retained for reuse across interactions or executions.

### Q10. How do you implement human approval?

I would use LangGraph interrupt functionality to pause the workflow, persist its state using a checkpointer, and resume after an authorized human provides a decision.

---

# 16. Production Architecture Best Practices

For enterprise applications:

1. Use FastAPI to expose workflow APIs.
2. Use LangGraph for complex agent orchestration.
3. Use LangChain integrations for models, prompts, retrieval, and tools where appropriate.
4. Use persistent checkpointing.
5. Use structured state definitions.
6. Implement retries and timeouts.
7. Apply authorization before tool execution.
8. Use human approval for high-impact operations.
9. Monitor token consumption and execution latency.
10. Maintain audit logs and workflow traces.

---

# 17. Quick Revision

| Concept | Meaning |
|---|---|
| LangChain | LLM application framework |
| LangGraph | Stateful workflow orchestration |
| State | Shared workflow information |
| Node | Individual task or function |
| Edge | Workflow connection |
| Conditional Edge | Dynamic routing |
| Reducer | Combines state updates |
| Checkpoint | Persisted workflow state |
| Thread ID | Identifies checkpointed workflow history |
| Interrupt | Pauses execution for external input |
| Agent | Performs a specialized task |
| Orchestrator | Coordinates agents |
| Short-term memory | Current conversation/workflow context |
| Long-term memory | Information retained across interactions |

**Final architectural principle:** LangChain helps connect the AI components, while LangGraph helps control how those components work together through stateful, conditional, and recoverable workflows.
