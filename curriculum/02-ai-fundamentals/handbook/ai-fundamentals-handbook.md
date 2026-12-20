# Technical AI PM Handbook: AI Fundamentals

This is a **quick-reference handbook**. Use the nine linked lessons for the detailed explanations and original decision scenarios.

## Technology selection cheat sheet

| Task | First approach to investigate | Key limitation |
|---|---|---|
| Exact field or identifier validation | Rules and schema checks | Cannot infer flexible meaning |
| Predict failure from sensor history | Traditional supervised ML | Requires representative labels |
| Interpret complex natural-language clauses | LLM with source context | Can misread obligations |
| Find differently worded related requirements | Embeddings + hybrid search | Similarity is not equivalence |
| Answer from current project documents | RAG | Retrieval can miss evidence |
| Stable specialized output behavior | Prompting, then consider fine-tuning | Fine-tuning is not current project knowledge |
| Adaptive open-ended cross-system actions | Agent with tools | More control and failure complexity |

## Essential concepts

- **Training:** Updating model parameters using data.
- **Inference:** Running a trained model on a request.
- **Token:** Model-specific unit of text; not necessarily one word.
- **Context window:** Limit on input and generated content considered in a request.
- **Embedding:** Numeric representation used for similarity search.
- **Semantic search:** Retrieval based on learned meaning patterns rather than exact wording alone.
- **RAG:** Retrieve external evidence before generating an answer.
- **Fine-tuning:** Further train model parameters for a defined behavior.
- **Tool calling:** Model requests a controlled external operation.
- **Agent:** System that adaptively chooses actions toward a goal.
- **Structured output:** Machine-readable response constrained by a schema; does not prove truth.

## Requirements comparison: candidate pipeline

1. Parse authorized documents and retain identifiers, versions and source offsets.
2. Check mandatory fields and exact values with deterministic logic.
3. Retrieve related candidates using keyword and embedding search.
4. Compare source passages using LLMs where semantic interpretation helps.
5. Check citations and critical numbers/conditions against the source.
6. Present proposed findings for human approval or rejection.
7. Evaluate retrieval recall, match precision/recall, citation validity, time and cost.

**Guardrail:** This is a proposed architecture, not a validated design. No unattended contractual compliance approval.

## Architecture decision checklist

- What user job is being improved? What is the current baseline?
- Which steps are deterministic, and which need language understanding?
- What data and permissions are required? Are versions current?
- Can a simpler method satisfy the same need?
- How will missed evidence, incorrect matches and unsupported citations be detected?
- What are end-to-end token, latency and operating costs?
- What evaluation dataset, human controls and release gates are required?

## RAG versus fine-tuning

**RAG:** Update the source and index when documents change. Measure retrieval and citation quality.

**Fine-tuning:** Consider for persistent task-behavior problems with high-quality labeled examples. Still retrieve current project evidence.

## Structured-output example

```json
{
  "requirement_a": "REQ-001",
  "requirement_b": "REQ-045",
  "relationship": "potential_conflict",
  "difference": "5 working days versus 10 calendar days",
  "requires_review": true
}
```

Validate both schema and source-grounded meaning.

## References

- [Microsoft Learn](https://learn.microsoft.com/en-us/training/)
- [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course)
- [Hugging Face Learn](https://huggingface.co/learn)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
