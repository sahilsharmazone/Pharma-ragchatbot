# AI-Powered Product Knowledge Search (RAG) — Chemical/Pharma Industry

A simple RAG-based search engine over dummy chemical/pharma CSV data.

**Tech Stack:**
- **Embeddings:** `sentence-transformers/all-MiniLM-L6-v2`
- **Vector DB:** Pinecone (serverless)
- **LLM:** Ollama `mistral:7b-instruct-q4_K_M` (runs locally)
- **API:** FastAPI
- **Exports:** Excel, PDF, PowerPoint, PNG bar chart

---

## Project Structure

```
Pharma ragchatbot/
├── data/                  # 14 dummy CSV files
├── app.py                 # FastAPI application
├── build_index.py         # Embeds data → Pinecone
├── data_loader.py         # Loads + unifies all CSVs
├── config.py              # Central configuration
├── requirements.txt
├── .env.example
└── README.md
```

---

## Setup

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure environment

```bash
cp .env.example .env
# Edit .env with your Pinecone API key
```

### 3. Start Ollama (if not running)

```bash
ollama pull mistral:7b-instruct-q4_K_M
ollama serve
```

### 4. Build the vector index

```bash
python build_index.py
```

### 5. Start the API server

```bash
python app.py
# or: uvicorn app:app --reload --port 8000
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/search?query=<text>` | Search + AI summary |
| `GET` | `/export/excel?query=<text>` | Download `.xlsx` |
| `GET` | `/export/pdf?query=<text>` | Download `.pdf` |
| `GET` | `/export/ppt?query=<text>` | Download `.pptx` |
| `GET` | `/export/graph?query=<text>` | Download `.png` chart |

### Example Queries

```
/search?query=Find suppliers of Metformin in Europe
/search?query=API manufacturers certified with ISO in India
/search?query=Registered products in Argentina
```

---

## Interactive Docs

Visit **http://localhost:8000/docs** for the auto-generated Swagger UI.
