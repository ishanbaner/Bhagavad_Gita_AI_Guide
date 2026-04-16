# Bhagavad Gita AI Guide: Semantic Search & Spiritual RAG

This project implements a **Retrieval-Augmented Generation (RAG)** system designed to provide spiritual guidance based on the Bhagavad Gita. It uses semantic search to find the most relevant verses for a user's emotional or spiritual query and then uses a Large Language Model (LLM) to provide a compassionate explanation.

## ✨ Features
- **Semantic Search:** Uses `sentence-transformers` (all-MiniLM-L6-v2) to understand the intent behind queries rather than just keyword matching.
- **Efficient Indexing:** Utilizes `FAISS` for lightning-fast similarity searching across all 701 verses.
- **Automated Text Synthesis:** Pre-processes raw word-meanings into fluent English sentences for better embedding quality.
- **AI Guidance:** Integrated with Hugging Face Inference API (`Llama-3`) to generate context-aware, wise responses.
- **Multilingual Support:** Includes `deep-translator` to provide Google Translate versions of original Sanskrit shlokas.

## ⚙  Technical Stack
- **Language:** Python
- **Vector DB:** FAISS (Facebook AI Similarity Search)
- **Embeddings:** Sentence-Transformers
- **LLM:** Meta Llama-3 (via Hugging Face API)
- **Data Source:** Gita JSON API (Sanskrit + English meanings)

## How it Works
1. **Data Ingestion:** The system fetches 701 verses from a remote JSON source.
2. **Preprocessing:** Raw word-meanings are cleaned and synthesized into coherent sentences.
3. **Indexing:** These sentences are converted into 384-dimensional vectors and stored in a FAISS index.
4. **Querying:** When a user enters a feeling (e.g., "I feel attached"), the system finds the top 3 mathematically similar verses.
5. **Generation:** The retrieved verses are fed into Llama-3 as context to generate a personalized spiritual response.

## ⚒  Setup
1. **API Key:** You will need a Hugging Face Token stored in your Colab secrets as `HF_TOKEN`.
2. **Installation:**
   ```bash
   pip install sentence-transformers faiss-cpu deep-translator huggingface_hub
   ```
3. **Run:** Execute the notebook cells sequentially to initialize the model and start the guidance system.
