# Local AI Setup – Sources & Downloads

Everything used for the **local** side of the comparison in the talk
*"Local vs. Cloud AI in the Public Sector"* (TYPO3 Camp Africa 2026).
All components are free and open source and run without internet once downloaded.

**Our test machine:** office PC, Intel i5-10500, 32 GB RAM, no GPU, Windows 11.

📄 **Slides of the talk:** [Local vs. Cloud AI in the Public Sector (PDF)](slides/Local-vs-Cloud-AI-TYPO3-Camp-Africa-2026.pdf)

> 💬 **Questions, ideas or your own experiences?** Join the [Discussions](https://github.com/raimundlandig/local-ai-setup/discussions) – every question is welcome.

## 1. Foundation

| What | Why | Download |
|---|---|---|
| **Docker Desktop** | Runs Ollama, Open WebUI and ChromaDB as containers | https://www.docker.com/products/docker-desktop/ |
| **WSL 2** (Windows only) | Linux backend for Docker Desktop | https://learn.microsoft.com/windows/wsl/install |

## 2. Model server

| What | Why | Download |
|---|---|---|
| **Ollama** | Downloads and runs open models (LLM + embedding) on CPU or GPU | https://ollama.com/download · https://github.com/ollama/ollama |
| Ollama Docker image | Same, as a container (used in our setup) | https://hub.docker.com/r/ollama/ollama |

## 3. Models (download via Ollama)

| Model | Role | Size (approx.) | Command | Model page |
|---|---|---|---|---|
| **bge-m3** (BAAI) | Embedding: text → 1,024 numbers, 100+ languages | 1.2 GB | `ollama pull bge-m3` | https://ollama.com/library/bge-m3 · https://huggingface.co/BAAI/bge-m3 |
| **Qwen3 4B Instruct** (Alibaba) | Answer model used in our test | 2.5 GB | `ollama pull qwen3:4b-instruct-2507-q4_K_M` | https://ollama.com/library/qwen3 · https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507 |
| Qwen3 14B | Better answers, needs more RAM / a GPU | 9 GB | `ollama pull qwen3:14b` | https://ollama.com/library/qwen3 |
| Qwen3.5 4B | Newer version of the 4B class (also reads images) | 4 GB | `ollama pull qwen3.5:4b` | https://ollama.com/library/qwen3.5 · https://huggingface.co/Qwen/Qwen3.5-4B |
| Llama 3.2 3B (Meta) | Alternative small answer model | 2 GB | `ollama pull llama3.2` | https://ollama.com/library/llama3.2 · https://www.llama.com |
| Gemma 3 4B (Google) | Alternative open model, also reads images | 3.4 GB | `ollama pull gemma3:4b` | https://ollama.com/library/gemma3 |

Rule of thumb: on a PC **without GPU**, stay at 4–8 billion parameters.

## 4. Vector database & user interface

| What | Why | Download |
|---|---|---|
| **Open WebUI** | Chat interface with document upload (RAG), user accounts, API | https://github.com/open-webui/open-webui · Quick start: https://docs.openwebui.com/getting-started/quick-start |
| **ChromaDB** | Vector database – built into Open WebUI by default, also available standalone | https://www.trychroma.com · https://github.com/chroma-core/chroma · Docker: https://hub.docker.com/r/chromadb/chroma |

## 5. Alternatives

| What | When | Link |
|---|---|---|
| llama.cpp | Lean engine behind many local tools, maximum control | https://github.com/ggml-org/llama.cpp |
| LM Studio | Desktop app with a graphical interface, no Docker | https://lmstudio.ai |
| PostgreSQL + pgvector | If PostgreSQL already runs in the organisation | https://github.com/pgvector/pgvector |
| Qdrant | Dedicated vector database for large collections | https://qdrant.tech |
| Apache Solr (EXT:solr) | Vector search inside existing TYPO3 search | https://extensions.typo3.org/extension/solr |

## 6. Fine-tuning (LoRA)

| What | Link |
|---|---|
| Hugging Face PEFT | https://github.com/huggingface/peft |
| Unsloth | https://github.com/unslothai/unsloth |
| LLaMA Factory | https://github.com/hiyouga/LLaMA-Factory |

## Quick start (Docker)

```bash
# 1. Model server
docker run -d --name ollama -p 127.0.0.1:11434:11434 -v ollama:/root/.ollama ollama/ollama

# 2. Models
docker exec ollama ollama pull bge-m3
docker exec ollama ollama pull qwen3:4b-instruct-2507-q4_K_M

# 3. Chat interface with RAG (ChromaDB built in) → http://localhost:3000
docker run -d --name open-webui -p 127.0.0.1:3000:8080 \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  -e RAG_EMBEDDING_ENGINE=ollama -e RAG_EMBEDDING_MODEL=bge-m3 \
  -v open-webui:/app/backend/data ghcr.io/open-webui/open-webui:main
```

In Open WebUI: create the first account (becomes admin) → *Workspace → Knowledge* → upload your documents → ask questions with `#` + knowledge base.

## Questions & feedback

Ask questions, share your hardware results or suggest better tools in the [Discussions](https://github.com/raimundlandig/local-ai-setup/discussions). Found a broken link? Please mention it there as well.

*Links checked on 5 December 2026. Model sizes are approximate (4-bit quantised).*
