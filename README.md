# TripMate AI – Multi-Agent Travel Planner

An AI-powered travel planning application built with LangGraph that generates personalized travel itineraries using multiple specialized agents.

## Live Demo

**Live Application:** https://tripmate-ai-secg.onrender.com/

## Overview

TripMate AI simplifies travel planning by coordinating multiple AI agents to research destinations, retrieve flight information, suggest accommodations, and generate structured travel itineraries based on user requirements.

The application uses LangGraph to orchestrate the workflow and Groq-powered LLMs to generate travel recommendations.

## Features

- **AI-Powered Itinerary Generation:** Generates personalized day-by-day travel plans.
- **Flight Information:** Retrieves flight schedules and status using AviationStack API.
- **Destination Research:** Uses Tavily to research destinations and travel information.
- **Hotel Recommendations:** Finds accommodation suggestions based on destination requirements.
- **Multi-Agent Architecture:** Uses LangGraph to coordinate specialized travel agents.
- **Human-in-the-Loop:** Supports itinerary review and refinement.
- **Persistent Checkpointing:** Uses PostgreSQL for workflow state persistence.
- **Web Interface:** FastAPI-powered application for interacting with the travel planner.
- **Docker Support:** Containerized application deployment.

## Tech Stack

| Category | Technologies |
|---|---|
| Language | Python |
| AI / LLM | Groq, LangChain |
| Agent Orchestration | LangGraph |
| Destination Research | Tavily API |
| Flight Information | AviationStack API |
| Database | PostgreSQL |
| Backend | FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Containerization | Docker |

## Architecture

The application follows a sequential multi-agent workflow orchestrated using LangGraph.

1. **Flight Agent:** Retrieves flight information based on the travel query.
2. **Hotel Agent:** Researches accommodation options using Tavily.
3. **Itinerary Agent:** Generates a structured travel itinerary using the collected information.
4. **Final Agent:** Produces the final travel plan.

PostgreSQL is integrated with LangGraph checkpointing to persist workflow state.

## Project Structure

```text
TripMate-AI/
│
├── static/
│   ├── style.css
│   └── script.js
│
├── templates/
│   └── index.html
│
├── tools/
│   ├── tavily_tool.py
│   └── flight_tool.py
│
├── app.py
├── backend.py
├── test.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
└── .gitignore
```

## Getting Started

### Prerequisites

- Python 3.11+
- PostgreSQL
- Docker (optional)
- API keys for Groq, Tavily and AviationStack

### 1. Clone the repository

```bash
git clone https://github.com/Deepal22/TripMate-AI.git
cd TripMate-AI
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows:**
```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**
```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/tripmateAI?sslmode=disable

GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key

DEFAULT_ORIGIN_IATA=BOM
```

Replace the placeholder credentials with your own values.

### 5. Run the application

```bash
python app.py
```

Open:

```text
http://localhost:8000
```

## Docker Setup

### Build the Docker image

```bash
docker build -t tripmate-ai .
```

### Run the container

```bash
docker run -p 8000:8000 --env-file .env tripmate-ai
```

Open:

```text
http://localhost:8000
```

**Note:** When running Docker on Windows with PostgreSQL installed on the host machine, use `host.docker.internal` instead of `localhost` in the database connection URL.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Web application |
| GET | `/health` | Health check |
| POST | `/api/travel` | Generate a travel itinerary |

## Environment Variables

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection URL |
| `GROQ_API_KEY` | Groq API authentication |
| `TAVILY_API_KEY` | Tavily API authentication |
| `AVIATIONSTACK_API_KEY` | AviationStack API authentication |
| `DEFAULT_ORIGIN_IATA` | Default departure airport code |

## Future Improvements

- Real-time hotel availability and pricing.
- Flight fare integration.
- More flexible multi-city itinerary planning.
- Improved itinerary personalization.
- Additional travel data integrations.

---

*Built with Python, LangGraph and AI-powered travel research.*
