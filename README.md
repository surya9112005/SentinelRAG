# SentinelRAG

A **Graph-based Retrieval-Augmented Generation (GraphRAG) blueprint and notebook
prototype for medical-device post-market surveillance**.

SentinelRAG answers evidence-backed questions such as *"Has this device failure
happened before, what changed over time, and what evidence supports the answer?"*
across messy sources: FDA/openFDA adverse-event reports, recall notices, manuals,
research papers, service logs and call transcripts.

## Architecture

1. **Ingestion & dataset creation** — pull openFDA / HF datasets, clean and structure them
2. **Layout-aware parsing + hybrid retrieval** — BM25 keyword search combined with vector similarity
3. **Knowledge graph construction** — extract `Device → Problem → Event → Recall → Firmware`
   relationships with an LLM and store them in Neo4j Aura; run Leiden community detection
4. **Incremental ingestion** — checkpointed, resumable pipeline to handle weekly data updates
5. **Citation-first answer generation** — generate answers grounded in retrieved evidence

## Notebooks

| Notebook | Purpose |
| --- | --- |
| `SentinelRAG Student Brief.docx` | Project brief: problem statement, architecture and learning objectives |
| `dataset-creation.ipynb` | Build and publish the adverse-event dataset to Hugging Face Hub |
| `data_incrementation-2.ipynb` | Fast incremental ingestion with checkpoints + Gemini/HF/Neo4j config |
| `graph_rag.ipynb` | Neo4j graph construction, Mistral 7B entity extraction, Leiden clustering, hybrid BM25 + graph retrieval |
| `pipeline.ipynb` | End-to-end MDR hybrid RAG pipeline |

The notebooks are Colab-oriented research artifacts and require external API keys and
a Neo4j instance to run.

## Configuration (important — no secrets in this repository)

Set your own credentials in a local `.env` or directly in the notebook `CONFIG` blocks:

- `YOUR_HF_TOKEN` — Hugging Face token (read/write for dataset upload)
- `YOUR_NEO4J_URI`, `YOUR_NEO4J_USERNAME`, `YOUR_NEO4J_PASSWORD` — Neo4j Aura credentials
- `YOUR_GEMINI_API_KEY` — Google Gemini API key

All API keys, tokens and database passwords were removed from the notebooks and git
history. **Rotate any previously exposed credentials** before reusing them.

## Provenance

This repository was previously hosted as a fork of
[Amulya-Saibewar/SentinelRAG](https://github.com/Amulya-Saibewar/SentinelRAG) and
has been re-uploaded here as a standalone repository.

## Disclaimer

Research prototype for learning and demonstration; not a certified medical device
or clinical decision-support system.

## License

MIT — see [LICENSE](LICENSE).
