# PDF Question Answering with RAG

A small Streamlit app that lets you upload one PDF and ask questions about it. It retrieves relevant text with FAISS and asks an OpenAI chat model to answer from that context.

> Learning project: answers can be incomplete or wrong. Check important information against the original PDF.

## What it does

- Accepts a PDF upload in the Streamlit interface.
- Extracts text with PyPDF and splits it into 1,000-character chunks with 200-character overlap.
- Creates embeddings with `text-embedding-3-small` and stores them in a FAISS index for the current session.
- Retrieves relevant passages for each question and uses `gpt-4o-mini` to draft an answer.
- Instructs the model to say when the answer is not in the provided context.

## Built with

Python · Streamlit · LangChain · OpenAI · FAISS · PyPDF

## Run locally

You’ll need Python 3.10 or newer and an OpenAI API key.

1. Clone the repository and enter the project folder:

   ```bash
   git clone https://github.com/Aryan24022007/RAG.git
   cd RAG
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Windows PowerShell:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

   macOS or Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.env` file in the project folder:

   ```env
   OPENAI_API_KEY=your_api_key
   ```

   Keep the key private. The repository’s `.gitignore` excludes `.env`.

5. Start the app:

   ```bash
   streamlit run main.py
   ```

## How it works

```text
PDF upload → text extraction → overlapping chunks → embeddings → FAISS retrieval
                                                                   ↓
Question → relevant passages → context-based prompt → answer
```

The uploaded PDF is written to a temporary file while it is read, then removed. The vector index lives in Streamlit session state and is not saved between sessions. Uploading another PDF replaces the current index.

## Current limits

- One PDF is active per session.
- Scanned PDFs may need OCR; this app does not perform OCR.
- The app needs an internet connection and an OpenAI API key.
- The model may still produce an incorrect answer, even when prompted to use only retrieved context.

## Project files

- `main.py` — Streamlit interface and retrieval flow
- `requirements.txt` — Python dependencies
