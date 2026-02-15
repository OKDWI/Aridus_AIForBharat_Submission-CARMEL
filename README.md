# Carmel AI

An AI-driven cinematic music generation system that transforms natural language emotional prompts into narrative-structured multimedia mixtapes.

## Project Structure

```
.
├── backend/                 # Python FastAPI backend
│   ├── agents/             # AI agent modules
│   ├── api/                # API endpoints
│   ├── database/           # Database utilities
│   ├── models/             # Pydantic data models
│   ├── utils/              # Utility functions
│   ├── requirements.txt    # Python dependencies
│   ├── .env                # Environment variables
│   └── venv/               # Python virtual environment
│
└── frontend/               # Next.js frontend
    ├── app/                # Next.js app directory
    ├── components/         # React components
    ├── lib/                # API client utilities
    ├── public/             # Static assets
    └── .env.local          # Frontend environment variables
```

## Setup Instructions

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Activate the virtual environment:
   - Windows: `.\venv\Scripts\Activate.ps1`
   - Unix/Mac: `source venv/bin/activate`

3. Install dependencies (already done):
   ```bash
   pip install -r requirements.txt
   ```

4. Configure environment variables in `.env`:
   - Set `DATABASE_URL` to your PostgreSQL connection string
   - Add your `SPOTIFY_CLIENT_ID` and `SPOTIFY_CLIENT_SECRET`
   - Add your `OPENAI_API_KEY`

5. Run the FastAPI server:
   ```bash
   uvicorn main:app --reload --port 8000
   ```

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies (already done):
   ```bash
   npm install
   ```

3. Configure environment variables in `.env.local`:
   - Set `NEXT_PUBLIC_API_URL` to your backend URL (default: http://localhost:8000)

4. Run the development server:
   ```bash
   npm run dev
   ```

### Database Setup

1. Install PostgreSQL 15+

2. Create the database:
   ```sql
   CREATE DATABASE carmel_ai;
   ```

3. Run migrations (to be implemented in task 2)

## Technology Stack

- **Backend**: Python 3.11+, FastAPI, asyncio
- **Frontend**: Next.js 14+, React, TypeScript, Tailwind CSS
- **Database**: PostgreSQL 15+
- **External APIs**: Spotify, OpenAI, Image Generation

## Requirements

- Python 3.11+
- Node.js 18+
- PostgreSQL 15+
- API keys for Spotify, OpenAI, and Image Generation services
