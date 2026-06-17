# Mother Helper Agent - Backend

This directory contains the FastAPI backend for the Mother Helper Agent.

## 🚀 Features

- **FastAPI**: High-performance Python web framework.
- **SQLModel**: ORM for PostgreSQL.
- **Gemini AI**: Integration with Gemini 1.5 Flash.
- **Retrieval-Augmented Generation (RAG)**: AI querying over family data.

## ⚙️ Setup

1. **Install uv**:
   Follow the instructions at [https://github.com/astral-sh/uv](https://github.com/astral-sh/uv).

2. **Sync Dependencies**:
   ```bash
   uv sync
   ```

3. **Environment Variables**:
   Create a `.env` file with the following:
   ```env
   DATABASE_URL=postgresql://user:password@localhost/dbname
   GEMINI_API_KEY=your_api_key
   ```

4. **Run Server**:
   ```bash
   uv run uvicorn main:app --reload
   ```

Refer to the [root README](../README.md) for full project documentation.
