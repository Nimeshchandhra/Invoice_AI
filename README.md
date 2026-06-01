# 📄 AI Invoice Assistant

An AI-powered invoice processing and querying system built using Retrieval-Augmented Generation (RAG), FAISS vector database, and LLM APIs. The system enables intelligent extraction and querying of invoice information directly from uploaded PDF documents.

## 🚀 Features

- Upload and process PDF invoices
- Semantic search using FAISS vector database
- Intelligent querying using LLMs
- Hybrid architecture:
  - Rule-based extraction for accuracy
  - LLM reasoning for flexible queries
- Multi-invoice support
- Real-time invoice Q&A
---

## 🧠 Tech Stack

### Backend
- **Python**
- **Flask**
- **REST APIs**

### AI / ML
- **Retrieval-Augmented Generation (RAG)**
- **FAISS Vector Database**
- **HuggingFace Embeddings**
- **NVIDIA LLM API**
- **Prompt Engineering**

### Deployment
- **Render**
- **Gunicorn**

---

## 📂 Project Structure

```bash
INVOICE_AI/
│
├── app.py
├── create_db.py
├── requirements.txt
├── runtime.txt
├── README.md
│
├── agents/
│   ├── analyzer.py
│   └── retriever.py
│
├── utils/
│   ├── embeddings.py
│   ├── llm.py
│   └── loader.py
│
├── templates/
│   └── index.html
│
├── static/
│   ├── style.css
│   └── script.js
│
├── data/
└── vectorstore/
```

# ⚙️ Installation

## 1. Clone Repository
```bash
git clone https://github.com/Nimeshchandhra/Invoice_AI.git
cd Invoice_AI
```

## 2. Create Virtual Environment
```bash
python -m venv venv
```
- Windows:
```bash
venv\Scripts\activate
```
- Linux / Mac:
```bash
source venv/bin/activate
```

## 3. Install Dependencies
```bash
pip install -r requirements.txt
```

## 🔑 Environment Variables
Create a `.env` file in the root directory:
```plaintext
NVIDIA_API_KEY=your_api_key_here
```

## ▶️ Run Locally
```bash
python app.py
```
Application runs on: http://127.0.0.1:5000

# ☁️ Deployment (Render)
Start Command:
```bash
gunicorn app:app --bind 0.0.0.0:$PORT --timeout 120
```

# 🔌 API Documentation

## 1️. Upload Invoice

Upload a PDF invoice and create vector embeddings for querying.

### Endpoint

```http
POST /upload
```

---

### Request

#### Content-Type

```http
multipart/form-data
```

#### Body

| Field | Type | Description |
|------|------|------|
| file | PDF File | Invoice PDF |

---

## Example Usage (cURL)

```bash
curl -X POST http://127.0.0.1:5000/upload \
-F "file=@invoice.pdf"
```

---

## Example Response

```json
{
  "message": "Invoice uploaded successfully",
  "invoice_id": "invoice_123.pdf",
  "invoice_data": {
    "vendor": "SuperStore",
    "total_amount": "$6.27",
    "date": "Nov 23 2012",
    "item_name": [
      "Acco Expandable Hanging Binders"
    ]
  }
}
```

---

## 2️⃣ Query Invoice

Ask questions about uploaded invoices using RAG + LLM.

### Endpoint

```http
POST /query
```

### Request

#### Content-Type

```http
application/json
```

#### Body

```json
{
  "query": "What is the total amount due?"
}
```

---

## Example Usage (cURL)

```bash
curl -X POST http://127.0.0.1:5000/query \
-H "Content-Type: application/json" \
-d "{\"query\":\"Who is the vendor?\"}"
```

## Example Responses

### Vendor Query

```json
{
  "answer": "SuperStore"
}
```

---

### Total Amount Query

```json
{
  "answer": "$6.27"
}
```

---

### Item Query

```json
{
  "answer": "Acco Expandable Hanging Binders"
}
```

---

## 3️⃣ Clear Chat / Reset Session

Clear uploaded invoice data and chat history.

### Endpoint

```http
POST /clear
```

## Example Usage

```bash
curl -X POST http://127.0.0.1:5000/clear
```

---

## Example Response

```json
{
  "message": "Session cleared successfully"
}
```
# 🧪 Sample Workflow

## Step 1 - Upload Invoice

```bash
curl -X POST https://invoice-ai-223l.onrender.com/upload \
-F "file=@invoice.pdf"
```

---

## Step 2 - Ask Questions

```bash
curl -X POST https://invoice-ai-223l.onrender.com/query \
-H "Content-Type: application/json" \
-d "{\"query\":\"What is the total amount?\"}"
```

---

# 💡 Supported Queries

- What is the invoice total?
- Who is the vendor?
- What is the invoice date?
- List all line items
- What is the shipping address?
- What is the invoice ID?

---

# 🧠 Architecture

```text
PDF Upload
    ↓
Text Extraction
    ↓
Chunking
    ↓
Embeddings
    ↓
FAISS Vector DB
    ↓
Retriever
    ↓
LLM Query Engine
    ↓
Response
```
