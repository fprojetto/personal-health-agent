# personal-health-agent
Local-first, privacy-preserving Retrieval-Augmented Generation (RAG) architecture in the context of a Personal Health Agent.

## Research questions

1. To what extent can a local-first, privacy-preserving Retrieval-Augmented Generation (RAG) architecture achieve comparable clinical faithfulness and retrieval accuracy to cloud-based baselines in the context of personal health coaching?

### Sub-questions
1. Architecture: How can we engineer a robust local RAG pipeline that effectively ingests and retrieves complex HL7 FHIR patient data on consumer-grade hardware?
2. Performance: What is the quantifiable "privacy tax" (latency penalty and accuracy degradation) when moving from a GPT-4o cloud architecture to a quantized local model (e.g., Llama-3)?
