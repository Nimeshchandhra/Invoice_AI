# Invoice AI

Upload a PDF invoice and ask questions about its contents. The Flask app answers common questions from extracted fields and uses document search for questions that need more context.

**Python · Flask · Sentence Transformers · FAISS · NVIDIA API**

## How the app chooses an answer

| Example question | Path through the application |
| --- | --- |
| Who is the vendor? | Read the extracted vendor field. |
| What is the total amount? | Look up the stored total without asking the model to calculate it. |
| What is the price of the installation service? | Retrieve relevant passages and ask the model to answer from that context. |

[The upload handler](app.py) saves the PDF, splits its text and extracts fields. [The embedding module](utils/embeddings.py) uses `all-MiniLM-L6-v2` to build a FAISS index per filename. The [retriever](agents/retriever.py) selects context for the [language model](utils/llm.py).

## Run locally

The [runtime file](runtime.txt) specifies Python 3.10.13. Use a virtual environment and create a local `.env` file with `NVIDIA_API_KEY` set to your own API key. Keep it out of version control.

```sh
python -m pip install -r requirements.txt
python app.py
```

Open [Invoice AI](http://127.0.0.1:10000/). The server uses port **10000** unless `PORT` overrides it. The first upload may download the embedding model. Use a synthetic PDF with selectable text.

## Exercise the API

From a shell with curl, run these requests in order. Replace `sample.pdf` with a local file.

```sh
curl -F "file=@sample.pdf" http://127.0.0.1:10000/upload
curl -H "Content-Type: application/json" -d '{"query":"What is the total amount?"}' http://127.0.0.1:10000/query
curl -X POST http://127.0.0.1:10000/clear
```

Upload returns a processing message and extracted data. Query returns an `answer` field. After clearing, a query should return `No invoices uploaded`.

## Data handling and limits

- Queries use the most recently uploaded invoice. The current selection is shared across the server process.
- `/clear` resets in-memory records. Uploaded PDFs and indexes can remain under `data/` and `vectorstore/`.
- A repeated filename replaces its index. Use distinct filenames for separate test cases.
- Model requests may include invoice text. Use a private test environment and check answers against the original document.

For a single-process Gunicorn deployment, the entry point is `gunicorn app:app --bind 0.0.0.0:$PORT --timeout 120`. Shared hosting requires per-user storage and access controls first.
