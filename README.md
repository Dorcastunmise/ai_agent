# 🧠 RAG Agent – Intelligent PDF Knowledge Retrieval

This project implements a Retrieval-Augmented Generation (RAG) pipeline that allows users to upload PDFs, process their contents into semantic chunks, embed them using OpenRouter’s embedding API, and store them in a Qdrant vector database. Queries are handled through Inngest event-driven functions and answered intelligently using contextual retrieval powered by LLMs.

## 🚀 Key Features

PDF Ingestion and Chunking – Automatically reads and splits PDFs into semantically coherent text segments.

Vector Embedding Generation – Creates high-dimensional embeddings using OpenRouter’s openai/text-embedding-3-large model.

Qdrant Integration – Stores and retrieves vectors efficiently via Qdrant running in a Docker container.

Event-Driven RAG Workflow – Uses Inngest functions (rag/ingest_pdf, rag/query_pdf_ai) to manage ingestion and querying pipelines asynchronously.

FastAPI Interface – Exposes API endpoints for Inngest to interact with your RAG functions.

AI Query Answering – Combines retrieved document chunks with LLMs to produce accurate, context-grounded answers.

## 🧩 Project Structure
rag_agent/
├── main.py                # Inngest functions (ingest & query)
├── data_loader.py         # PDF loader and embedding logic
├── vector_db.py           # Qdrant database interface
├── custom_types.py        # Pydantic data models for events
├── .env                   # Environment variables
├── streamlit_app.py       # (Optional) Frontend for interacting with the agent
└── requirements.txt       # Dependencies

## ⚙️ Setup & Installation
1. Clone the Repository
git clone https://github.com/yourusername/rag_agent.git
cd rag_agent

2. Create Virtual Environment
uv init rag_agent --python 3.11
uv sync


(or use Anaconda if preferred)

3. Install Dependencies
pip install -r requirements.txt

4. Configure Environment

Create a .env file in the project root:

OPENROUTER_API_KEY=your_openrouter_api_key_here

## 🧱 Running the Qdrant Vector Database

To start a local Qdrant instance using Docker:

docker run -d --name qdrantRagDB -p 6333:6333 -v "./qdrant_storage:/qdrant/storage" qdrant/qdrant

## ⚡ Running the Backend (Inngest + FastAPI)

Start the FastAPI app:

uv run fastapi dev main.py


Then, to view and trigger Inngest events, run:

npx inngest-cli@latest dev -u http://127.0.0.1:8000/api/inngest --no-discovery

## 💡 Running the Frontend (Streamlit)

To interact with the agent via a user interface:

uv run streamlit run .\streamlit_app.py

## 🔍 How It Works

Ingest PDF

Triggers the rag/ingest_pdf event.

Extracts text, splits it into chunks, embeds them, and upserts into Qdrant.

Query AI

Triggers the rag/query_pdf_ai event.

Embeds the user query, searches Qdrant for similar chunks, and uses the retrieved context to answer with the LLM.

## Event Monitoring

All process logs and progress can be tracked through Inngest Dev CLI.

## 🧠 Technologies Used

Python 3.11

FastAPI

Inngest

Qdrant

OpenRouter (LLM & Embeddings)

Streamlit

LlamaIndex

dotenv

## 🧪 Example Workflow

Drop a PDF file into your designated folder or UI.

Trigger the rag/ingest_pdf Inngest event with the PDF path:

{
  "pdf_path": "data/sample.pdf",
  "source_id": "sample_doc"
}


Ask a question via the rag/query_pdf_ai event:

{
  "question": "What are the main findings discussed in the document?"
}


The agent fetches relevant context, sends it to the LLM, and returns a concise, evidence-based answer.

## 🧰 Troubleshooting

Embedding Error: Ensure your .env key is properly loaded and the os.getenv("OPENROUTER_API_KEY") call is used.

Qdrant Connection Error: Confirm Docker container is running on port 6333.

Event Not Showing in Inngest: Run:

npx inngest-cli@latest dev -u http://127.0.0.1:8000/api/inngest --no-discovery

## 🧾 License

This project is released under the MIT License.
Feel free to modify and extend it for your own RAG-based workflows.