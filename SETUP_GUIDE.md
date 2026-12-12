# NUML AI Student Assistant — Setup Guide

## What changed from the first prototype?
This version uses a real OpenAI model through the **Responses API** and the hosted **File Search** tool. The model can search uploaded NUML PDFs semantically and generate an answer grounded in those documents. This is a retrieval-augmented generation (RAG) assistant.

## Important: the AI needs a private API key
The app cannot call the model until an OpenAI API key and a document vector-store ID are configured. API use may incur charges. Ask a parent/guardian or teacher to help with account and billing setup if needed. Never send an API key in this chat, put it in source code, or upload it to GitHub.

## Setup — Windows / Mac
1. Install Python 3.10+.
2. Extract this ZIP.
3. Open Terminal / Command Prompt in the extracted folder.
4. Install dependencies:
   `pip install -r requirements.txt`
5. Set your API key as an environment variable (ask an adult/teacher to help with account access and billing):
   - Windows PowerShell: `$env:OPENAI_API_KEY="your-key"`
   - macOS/Linux: `export OPENAI_API_KEY="your-key"`
6. Collect publicly linked NUML PDFs:
   `python collect_official_docs.py`
7. Review the downloaded PDFs in `documents/`. Remove unrelated, duplicated, outdated or non-policy files. Check each document's version, effective date and campus scope.
8. Build the searchable knowledge base:
   `python ingest_documents.py`
   This creates a vector store and saves its ID in `data/vector_store_config.json`.
9. Set the vector store ID:
   - Windows PowerShell: `$env:NUML_VECTOR_STORE_ID="vs_..."`
   - macOS/Linux: `export NUML_VECTOR_STORE_ID="vs_..."`
   Use the exact ID from `data/vector_store_config.json`.
10. Start the website:
    `streamlit run app.py`

## Streamlit secrets for deployment
In your Streamlit hosting dashboard, add secrets (do not add them to GitHub):
```
OPENAI_API_KEY = "your-private-key"
NUML_VECTOR_STORE_ID = "vs_your_vector_store_id"
OPENAI_MODEL = "gpt-6.2-sol"
```
Also add `OPENAI_API_KEY`, `NUML_VECTOR_STORE_ID`, and optionally `OPENAI_MODEL` as environment variables if your hosting provider uses environment settings.

## How the document collector works
- It reads a small set of official NUML downloads/policy pages.
- It follows PDF links only on NUML-controlled domains.
- It saves PDFs locally and writes `data/source_manifest.csv`.
- It does not sign in, access student portals, or collect private records.
- A page may block automated access; the script reports that rather than bypassing restrictions.
- It does not guarantee complete coverage of every campus or every document.

## Before presenting answers as authoritative
Review documents manually. In particular:
- Prefer the newest effective policy.
- Confirm whether a policy applies to all campuses or one campus.
- Compare the 2026 examination rules with older 2023 PDFs; do not assume older documents remain current.
- Exclude superseded documents or clearly label them as historical.
- Confirm SOR, readmission, fee and deadline clauses with the relevant office.
- Keep the source manifest with the project.

## What the AI version does
- Natural-language question answering in English and Urdu.
- Semantic retrieval from uploaded official PDFs using OpenAI File Search.
- Uses a selected campus as context.
- Maintains conversation context within the current browser session.
- Displays retrieved filenames where available.
- Has strict instructions not to invent university rules.

## What it does not yet do
- It does not independently certify the validity of a NUML policy.
- Campus selection is context for the model; it is not a verified metadata filter. Do not upload campus-only files without clear filenames/scope.
- It is not an official NUML product and cannot make decisions.
- It does not guarantee citations with exact page numbers in this initial build.
- It is not yet deployed publicly.

## Project demonstration
Try:
- "What is the minimum attendance required to sit in the final exam?"
- "Explain semester freeze in simple Urdu."
- "What should a student do after receiving an SOR?"
- "Are these rules the same at all campuses?"
- "Which document supports your answer?"

A good answer should name its source document and clearly state when the indexed documents do not establish a current rule.
