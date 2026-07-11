# Local RAG System using n8n and Ollama

A clean, self-hosted Retrieval-Augmented Generation (RAG) pipeline built natively in n8n. This system separates data ingestion from retrieval, leveraging a shared Ollama embedding model to ensure identical vector mappings across both pipelines.

## 🚀 Architecture Overview
<img width="1630" height="640" alt="workflow_diagram" src="https://github.com/user-attachments/assets/e61157d0-f7e0-4e08-af43-da14956bcd3f" />


The project consists of two core sub-workflows:
1. **Load Data Flow:** Ingests raw files, processes them through a data loader, chunks the text, generates vector embeddings via Ollama, and inserts them into a vector store.
2. **Retriever Flow:** A chat interface that triggers an AI Agent. The agent utilizes a specialized Query Data Tool to fetch relevant context using the exact same shared Ollama embedding settings, grounding the Ollama Chat Model for precise responses.

## 🛠️ Tech Stack
* **Orchestration:** n8n
* **LLM & Embeddings:** Ollama (e.g., Llama 3 / Nomic-Embed-Text)
* **Vector Store:** (Mention what database you connected to, e.g., PostgreSQL/pgvector or Pinecone)

## 📦 How to Import & Run
1. Ensure you have **n8n** and **Ollama** running locally or in Docker.
2. Download the `n8n_rag_workflow.json` file from this repository.
3. Open your n8n instance, create a blank workflow, and select **Import from File** from the top-right menu.
4. Configure your credentials for the Ollama node (set your base URL, e.g., `http://localhost:11434`).
5. Run the **Load Data Flow** to upsert documents, then open the **Chat Interface** to test the retrieval!
