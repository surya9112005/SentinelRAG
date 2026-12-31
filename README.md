# SentinelRAG — GraphRAG for Medical-Device Post-Market Surveillance

> **Specialty:** A **Graph-based Retrieval-Augmented Generation (GraphRAG)
> blueprint and notebook prototype** for FDA/openFDA medical-device safety search,
> combining **layout-aware ingestion, hybrid BM25 + vector retrieval, a Neo4j
> knowledge graph, Mistral 7B entity extraction, and Gemini-powered incremental
> ingestion**.

## What this repository is

SentinelRAG answers evidence-backed questions such as *"Has this device failure
happened before, what changed over time, and what evidence supports the answer?"*
across FDA adverse-event reports, recall notices, manuals, research papers,
service logs, and call transcripts. `SentinelRAG Student Brief.docx` lays out the
full scalable architecture and learning objectives; 4 Colab notebooks implement
different parts of the pipeline.

## Why GraphRAG for this domain

Traditional RAG flattens everything into one text index — it misses exact model
numbers and codes, loses PDF table/page layout, and struggles to connect evidence
across time. SentinelRAG indexes evidence **twice**:

1. **Vector / hybrid index** (BM25 keywords + embeddings) for semantic + exact-code lookup
2. **Knowledge graph** (Neo4j) for relationship traversal:
   `Device → Problem → Event → Recall → Firmware`

Answers are **citation-first**: grounded in retrieved evidence rather than
hallucinated fluency.

## Specialties & notebook map

| File | Specialty |
| --- | --- |
| `SentinelRAG Student Brief.docx` | Full project brief: problem statement, architecture diagram, key learning areas (medical-device safety data, openFDA limits, multimodal evidence, privacy, citations) |
| `dataset-creation.ipynb` | Build, clean and publish the adverse-event dataset to Hugging Face Hub (`load_dataset` streaming + `HfApi` upload) |
| `data_incrementation-2.ipynb` | **Fast incremental ingestion** single-cell pipeline with checkpoints/resume (`CHECKPOINT_EVERY`, `save_checkpoint`/`load_checkpoint`), Gemini API generation, HF dataset sync, Neo4j updates — handles weekly openFDA data changes |
| `graph_rag.ipynb` | **Neo4j Aura knowledge-graph construction**: `Neo4jClient`, `BM25EntityResolver`, `KnowledgeGraphBuilder`, Mistral 7B (4-bit `BitsAndBytesConfig` on T4 GPU) JSON entity extraction, **Leiden community detection + summarizing**, and `HybridGraphRetriever` (BM25 over graph node descriptions + graph neighborhood queries) |
| `pipeline.ipynb` | End-to-end **MDR hybrid RAG pipeline** using `paraphrase-MiniLM-L3-v2` embeddings, batch size 2048, BM25 + vector fusion |

## Key engineering techniques

- **Hybrid retrieval:** BM25 exact-term matching combined with dense vector similarity
- **Graph enrichment:** entity resolution with BM25 before writing nodes/edges,
  Leiden clustering for community summaries
- **Incremental / resumable ingestion:** checkpointing avoids reprocessing the full
  dataset on each weekly openFDA update
- **Resource-aware LLM usage:** 4-bit quantized Mistral 7B with quota-exhaustion
  handling, `test_mode`/`test_limit` for safe development runs
- **Citation-first generation:** answers tied back to source evidence

## Setup (no secrets in this repository)

Credentials were removed from all notebooks and git history. Fill in your own values
in the `CONFIG` blocks / `.env`:

| Placeholder | Purpose |
| --- | --- |
| `YOUR_HF_TOKEN` | Hugging Face token (dataset read/write) |
| `YOUR_NEO4J_URI`, `YOUR_NEO4J_USERNAME`, `YOUR_NEO4J_PASSWORD` | Neo4j Aura credentials |
| `YOUR_GEMINI_API_KEY` | Google Gemini API key |

> **Rotate previously exposed credentials** (HF tokens, Neo4j Aura password,
> Gemini keys) — they were public in the original fork before scrubbing.

## Provenance

Previously hosted as a fork of
[Amulya-Saibewar/SentinelRAG](https://github.com/Amulya-Saibewar/SentinelRAG)
and re-uploaded here as a standalone repository (no fork badge).

## Disclaimer

Academic/learning blueprint — not a certified medical device or clinical
decision-support system.

## License

MIT — see [LICENSE](LICENSE).
