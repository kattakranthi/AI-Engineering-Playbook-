# Day 01 – AI Investment Research Assistant
## FDE System Design  – Financial Services

**Difficulty:** Intermediate  
**Domain:** Financial Services / Investment Research  
**Architecture:** RAG / LLM / Enterprise AI  

---

# 1. Business Problem

A financial investment firm has 500 investment analysts.

Currently, analysts spend several hours every day:

- Reading financial research reports.
- Reviewing company annual reports (10-K).
- Comparing financial performance across companies.
- Extracting information from PDFs.
- Preparing investment research summaries.

The firm wants to build an AI-powered Investment Research Assistant using RAG and LLMs.

### Example user queries

1. Compare Apple's financial performance over the last three years.
2. Summarize the latest annual report.
3. What are the major financial risks mentioned in the report?
4. Compare revenue growth across five companies.
5. Provide supporting references from the original documents.

# 2. Clarifying Questions for Business Stakeholders

Before designing the architecture, I would ask the business stakeholders the following questions.

### Business requirements

1. Who will use the application? Investment analysts, portfolio managers, or both?
2. What types of documents will be uploaded?
3. How many documents are currently available?
4. How frequently are documents updated?
5. Should users compare multiple companies and documents?
6. Should the application support multiple languages?
7. Do analysts need to export reports in PDF or Excel?

### Technical requirements

1. How many concurrent users should the system support?
2. What is the expected response time?
3. Are we allowed to use external LLM providers?
4. Which vector databases are approved?
5. What are the document retention requirements?
6. Are documents confidential or tenant-specific?
7. Do we need human approval before publishing research summaries?

# 3. Functional Requirements

1. Upload PDF and financial research documents.
2. Extract and process document content.
3. Convert document chunks into embeddings.
4. Store embeddings and metadata in a vector database.
5. Support natural-language queries.
6. Retrieve relevant documents using RAG.
7. Generate answers using an LLM.
8. Provide document citations and references.
9. Support comparison across multiple documents.
10. Export research summaries.

# 4. Non-Functional Requirements

| Requirement | Description |
|---|---|
| Scalability | Support 500 concurrent analysts |
| Availability | High availability and disaster recovery |
| Security | OAuth2/OIDC, JWT, RBAC |
| Privacy | Protect confidential financial information |
| Performance | Low-latency retrieval and response |
| Reliability | Retry, timeout, circuit breaker |
| Auditability | Track queries, sources, and responses |
| Accuracy | Ground responses in approved documents |
| Observability | Monitor latency, tokens, errors, and costs |

# 5. High-Level Architecture

```text
                 ANALYST APPLICATION
                         |
                         v
                    API GATEWAY
                         |
                   OAuth2 / OIDC
                         |
                         v
                    FASTAPI
                         |
                  AUTHORIZATION
                         |
                         v
                  INPUT GUARDRAILS
                         |
                         v
                   AI ORCHESTRATOR
                         |
             +-----------+-----------+
             |                       |
             v                       v
       INGESTION PIPELINE       QUERY PIPELINE
             |                       |
       Document Storage        Query Embedding
             |                       |
       Text Extraction         Hybrid Search
             |                       |
       Chunking                Vector Database
             |                       |
       Embedding Generation    Top-K Retrieval
             |                       |
       Vector Database         Reranking
             |                       |
             |                  Context Builder
             |                       |
             +-----------+-----------+
                         |
                         v
                        LLM
                         |
                  OUTPUT GUARDRAILS
                         |
                  CITATION VALIDATION
                         |
                         v
                   USER RESPONSE

             CROSS-CUTTING SERVICES
             Security | Audit | Monitoring
             Governance | Cost | Reliability
```

# 6. RAG Architecture

RAG has two major components:

1. Document ingestion pipeline.
2. User query and retrieval pipeline.

## 6.1 Document Ingestion Pipeline

The ingestion pipeline processes documents and stores their embeddings in a vector database.

### Steps

**Step 1: Centralized document repository**

Documents are uploaded to a centralized repository such as Azure Blob Storage or Amazon S3.

**Step 2: Document validation**

- Validate document formats.
- Scan for malicious files.
- Validate document metadata.
- Identify duplicate documents.

**Step 3: Text extraction**

Extract text from PDFs, annual reports, and financial research documents using document parsing tools.

**Step 4: Chunking**

Split large documents into smaller chunks.

For example:

- Chunk size: 500–1,000 tokens.
- Overlap: 50–100 tokens.

Chunking helps retrieve relevant sections rather than sending entire documents to the LLM.

**Step 5: Metadata enrichment**

Attach metadata to every chunk.

Example:

```json
{
  "document_id": "DOC123",
  "company": "Apple",
  "document_type": "Annual Report",
  "year": 2025,
  "tenant_id": "TENANT001",
  "version": "v2",
  "confidentiality": "restricted"
}
```

**Step 6: Embedding generation**

Convert document chunks into numerical vector representations using an embedding model.

**Step 7: Vector database storage**

Store:

- Embeddings.
- Document chunks.
- Document IDs.
- Metadata.
- Version information.

**Step 8: Document lifecycle management**

When documents are updated or deleted:

- Identify the affected document version.
- Remove or invalidate old chunks.
- Generate new embeddings.
- Update the vector database.
- Ensure stale content cannot be retrieved.

### Incremental ingestion vs batch ingestion

| Batch ingestion | Incremental ingestion |
|---|---|
| Processes documents in groups | Processes new or changed documents |
| Useful for initial indexing | Useful for ongoing updates |
| Can consume more resources | More efficient for frequent updates |

For large document collections, use asynchronous processing with message queues.

## 6.2 Query and Retrieval Pipeline

When an analyst asks a question, the system retrieves relevant documents and generates an answer.

### Steps

**Step 1: User query**

Example:

"Compare Apple's revenue growth over the last three years."

**Step 2: Authentication and authorization**

Validate the analyst's identity using OAuth2/OIDC and JWT.

Apply RBAC/ABAC and document-level permissions.

**Step 3: Input guardrails**

Check for:

- Malicious prompts.
- Prompt injection.
- Sensitive information.
- Invalid requests.
- Unsupported query types.

**Step 4: Query embedding**

Convert the user's natural-language question into an embedding using the embedding model.

**Step 5: Hybrid search**

Perform:

- Semantic similarity search using vector embeddings.
- Keyword search using BM25 or another lexical retrieval method.
- Metadata filtering for company, document type, year, and access permissions.

**Step 6: Top-K retrieval**

Retrieve the most relevant document chunks.

Example: Retrieve the top 10 candidates.

**Step 7: Reranking**

Use a reranking model to reorder retrieved chunks according to their relevance to the question.

Select the best five chunks for the context.

**Step 8: Context construction**

Combine the user's query and relevant document chunks into the LLM prompt.

**Step 9: LLM response generation**

The LLM generates an answer based on the retrieved context.

**Step 10: Output guardrails**

Validate:

- Response relevance.
- PII leakage.
- Unsupported claims.
- Hallucinations.
- Regulatory policy compliance.

**Step 11: Citation validation**

Return document names, page numbers, and source references supporting the answer.

If sufficient evidence is unavailable, the system should abstain rather than invent information.

# 7. Security and Governance

For a financial services application, security and compliance must be implemented across the architecture.

### Authentication

Use OAuth2/OIDC and JWT for secure authentication.

### Authorization

Use RBAC and ABAC to enforce user and document-level permissions.

### Data privacy

- Encrypt data at rest and in transit.
- Mask sensitive information.
- Apply data classification.
- Implement retention policies.
- Enforce tenant isolation.

### Prompt injection protection

Treat user input and retrieved documents as untrusted data.

Use input screening, instruction separation, restricted tool execution, and output validation.

### Auditability

Capture:

- User ID.
- Request ID.
- Timestamp.
- Document references.
- Model and prompt versions.
- Retrieved document IDs.
- Guardrail decisions.
- Final response.
- Human approval events.

Avoid logging raw sensitive information.

# 8. AI Evaluation and Testing

Evaluate the RAG pipeline before production deployment and continuously monitor it after deployment.

### Retrieval evaluation

| Metric | Purpose |
|---|---|
| Precision@K | How many retrieved documents are relevant? |
| Recall@K | Did retrieval find the relevant documents? |
| MRR | How highly ranked is the first relevant result? |
| NDCG | How well are relevant results ranked? |

### Generation evaluation

| Metric | Purpose |
|---|---|
| Faithfulness | Is the answer supported by retrieved context? |
| Answer relevance | Does the answer address the question? |
| Citation accuracy | Do citations support the claims? |
| Accuracy | Is the answer factually correct? |

Precision, recall, and F1 can also be used for suitable classification tasks, such as document classification or PII detection.

### Testing environments

**Development:**
- Unit testing.
- Integration testing.
- API testing.

**Pre-production:**
- RAG evaluation using a representative, approved dataset.
- Load testing.
- Security testing.
- Prompt injection testing.
- Model evaluation.

**Production:**
- Monitor response quality.
- Monitor latency and token usage.
- Track errors and guardrail failures.
- Collect analyst feedback.
- Periodically evaluate against a golden dataset.

# 9. Production Scalability and Reliability

### Scalability

- Deploy FastAPI services using Docker and Kubernetes.
- Use horizontal pod autoscaling.
- Scale ingestion workers independently.
- Use a scalable vector database.
- Partition or shard data when necessary.

### Caching

Use Redis for:

- Frequently asked questions.
- Reusable retrieval results.
- Embedding cache.

Cache keys must include relevant tenant, authorization, document-version, and model context to prevent cross-user data leakage.

### Asynchronous ingestion

Use Azure Service Bus, Kafka, or another message queue to decouple document uploads from document processing.

### Reliability

Implement:

- Timeouts.
- Retries with exponential backoff.
- Circuit breakers.
- Rate limiting.
- Bulkheads.
- Graceful degradation.

### LLM performance

- Use an appropriate model based on task complexity.
- Optimize prompt size.
- Limit unnecessary context.
- Monitor token consumption.
- Handle provider rate limits.
- Use approved fallback models where appropriate.

# 10. Interview Explanation – 2-Minute Answer

I would design this solution using a RAG-based architecture with two major pipelines: document ingestion and query processing.

For ingestion, I would use a centralized document repository such as Azure Blob Storage. Whenever documents are uploaded or updated, an asynchronous ingestion pipeline would extract the text, perform chunking, enrich the chunks with metadata, generate embeddings, and store them in a vector database.

For the query pipeline, the analyst submits a natural-language question through a FastAPI endpoint secured using OAuth2/OIDC. After authentication and authorization, the input guardrails validate the query.

The query is converted into an embedding, and we perform hybrid retrieval using semantic search, keyword search, and metadata filters. I would retrieve the top relevant chunks and use a reranking model to improve relevance.

The selected chunks are passed as context to the LLM, which generates a grounded response. Output guardrails validate the response, and citation validation ensures the analyst can trace the information back to the original documents.

For enterprise production readiness, I would implement tenant isolation, encryption, audit logging, observability, caching, asynchronous ingestion, and Kubernetes-based horizontal scaling.

I would also continuously evaluate retrieval quality, faithfulness, answer relevance, and citation accuracy.

# 11. Key Architectural Concepts to Remember

| Concept | Meaning |
|---|---|
| Embedding | Converts text into numerical vectors |
| Vector database | Stores embeddings and associated metadata |
| Similarity search | Finds semantically similar content |
| Hybrid search | Combines semantic and keyword search |
| Chunking | Splits documents into smaller sections |
| Reranking | Reorders retrieved chunks by relevance |
| RAG | Grounds LLM responses using external knowledge |
| Guardrails | Enforces input and output policies |
| Faithfulness | Measures support from retrieved context |
| RBAC | Role-based access control |
| ABAC | Attribute-based access control |
| Observability | Monitoring logs, metrics, and traces |

---

## Final Takeaway

A production-grade financial research assistant is not just an LLM connected to a vector database.

It is an enterprise AI platform combining:

1. Document ingestion and lifecycle management.
2. RAG-based retrieval.
3. LLM orchestration.
4. Security and tenant isolation.
5. AI governance and guardrails.
6. Evaluation and monitoring.
7. Scalability and reliability.

**Architectural principle:** The AI should provide accurate, explainable, traceable, and permission-aware answers grounded in approved financial documents.
