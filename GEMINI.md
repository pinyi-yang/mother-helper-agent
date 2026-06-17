# Mother Helper Agent

## Project Overview
The **Mother Helper Agent** is an AI-powered personal assistant designed to streamline family logistics. It helps track appointments, monitor health check histories, and scan emails for important family events, providing a unified chat interface for all family coordination.

## Core Features
- **Appointment Management**: Track, remind, and (eventually) schedule family appointments.
- **Email Intelligence**: Identify and summarize important family events from Gmail.
- **Health Tracking**: Maintain a history of health checks and medical milestones.
- **Smart Querying (RAG)**: Ask questions about family logistics and health history using a Retrieval-Augmented Generation system.

## Tech Stack
- **Frontend**: React (Vite) + TypeScript + Emotion (for styling).
- **Backend**: FastAPI (Python 3.12) + SQLModel (ORM).
- **Database**: PostgreSQL (for structured data and vector embeddings).
- **AI Engine**: Gemini 1.5 Flash via `google-genai` SDK.
- **Dependency Management**: `uv` for Python, `npm` for Node.js.

## Directory Structure
- `/frontend`: React application.
- `/backend`: FastAPI server and AI logic.
- `/docs`: Project documentation and architectural diagrams.

## Development Workflows
- **Backend**: 
  - Install dependencies: `uv sync`
  - Run server: `cd backend && uv run uvicorn main:app --reload`
- **Frontend**:
  - Install dependencies: `npm install`
  - Run dev server: `cd frontend && npm run dev`

## Coding Standards & Rules
- **TypeScript**: Mandatory for all frontend components and hooks.
- **Environment Variables**: Use `.env` files for secrets (API keys, database URLs). Never commit `.env` files.
- **Gemini CLI**: Use the project-level `GEMINI.md` to guide agent interactions.
- **Database Migrations**: Use Alembic for any changes to the PostgreSQL schema.
