# Mother Helper Agent

AI-powered personal assistant designed to streamline family logistics. It helps track appointments, monitor health check histories, and scan emails for important family events, providing a unified chat interface for all family coordination.

## 🚀 Features

- **Appointment Management**: Track, remind, and (eventually) schedule family appointments.
- **Email Intelligence**: Identify and summarize important family events from Gmail.
- **Health Tracking**: Maintain a history of health checks and medical milestones.
- **Smart Querying (RAG)**: Ask questions about family logistics and health history using a Retrieval-Augmented Generation system.

## 🛠️ Tech Stack

- **Frontend**: [React](https://react.dev/) (Vite) + [TypeScript](https://www.typescriptlang.org/) + [Emotion](https://emotion.sh/) (for styling).
- **Backend**: [FastAPI](https://fastapi.tiangolo.com/) (Python 3.12) + [SQLModel](https://sqlmodel.tiangolo.com/) (ORM).
- **Database**: [PostgreSQL](https://www.postgresql.org/) (for structured data and vector embeddings).
- **AI Engine**: Gemini 1.5 Flash via `google-genai` SDK.
- **Dependency Management**: [`uv`](https://github.com/astral-sh/uv) for Python, `npm` for Node.js.

## 📁 Directory Structure

- `/frontend`: React application.
- `/backend`: FastAPI server and AI logic.
- `/docs`: Project documentation and architectural diagrams.

## ⚙️ Getting Started

### Prerequisites

- [Python 3.12+](https://www.python.org/)
- [Node.js](https://nodejs.org/)
- [uv](https://github.com/astral-sh/uv)
- PostgreSQL database

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   uv sync
   ```
3. Set up environment variables:
   Create a `.env` file in the `backend` directory and add your configuration (database URL, API keys, etc.).
4. Run the server:
   ```bash
   uv run uvicorn main:app --reload
   ```

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
