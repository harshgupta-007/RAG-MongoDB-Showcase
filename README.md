# RAG with MongoDB Atlas and LangChain

This repository contains a full end-to-end **Retrieval-Augmented Generation (RAG)** application built with **MongoDB Atlas Vector Search**, **LangChain**, and **Google Gemini**.

By grounding large language models (LLMs) in our own unstructured data, this application acts as a domain-specific assistant capable of providing highly relevant answers while reducing hallucinations.

## 🚀 Features

- **Data Ingestion**: Parses and loads unstructured data from PDF files (`mongodb.pdf`).
- **Chunking Strategy**: Implements overlap-aware chunking using LangChain's `RecursiveCharacterTextSplitter`.
- **Vector Embeddings**: Uses HuggingFace `all-MiniLM-L6-v2` embeddings to represent textual chunks semantically.
- **Vector Search**: Leverages MongoDB Atlas Vector Search for high-performance semantic retrieval using vector indexing.
- **Generative AI**: Integrates Google Gemini (`gemini-2.5-flash`) to generate human-readable, grounded answers based solely on the retrieved context.

## 📁 Repository Structure

- `RAG_with_MongoDB_Showcase.ipynb`: The main, beautifully documented Jupyter Notebook containing the full execution pipeline.
- `requirements.txt`: Python dependencies needed to run the project.
- `mongodb.pdf`: The source knowledge base (The Little Book of MongoDB).

## 🛠️ Prerequisites

To run this project locally, you need:
1. Python 3.9+
2. A **MongoDB Atlas** cluster (M0 free tier is sufficient).
3. A **Google Gemini API Key** (or another LangChain-compatible LLM key).

## ⚙️ Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd RAG_using_ATLAS
   ```

2. **Set up a Virtual Environment**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows use: .\.venv\Scripts\activate
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configuration**
   Create a `key_param.py` file in the root directory (this file is ignored by git) or set environment variables:
   ```python
   MONGODB_URI = "mongodb+srv://<username>:<password>@<cluster>.mongodb.net/?appName=MongoDB-RAG"
   LLM_API_KEY = "your-google-gemini-api-key"
   ```

5. **MongoDB Atlas Vector Index**
   In your MongoDB Atlas UI, navigate to your cluster > **Search** > **Create Search Index** > **JSON Editor** and create a vector search index named `vector_index` on your `chunked_data` collection:
   ```json
   {
     "fields": [
       {
         "type": "vector",
         "path": "embedding",
         "numDimensions": 384,
         "similarity": "cosine"
       }
     ]
   }
   ```

6. **Run the Application**
   Open the Jupyter Notebook and execute the cells:
   ```bash
   jupyter notebook RAG_with_MongoDB_Showcase.ipynb
   ```

## 📜 License

This project is open-source and available under the MIT License.
