# NexusAI: LinkedIn Tech News Agent

An AI agent that follows real tech news, picks the stories that matter, and turns them into ready-to-publish LinkedIn posts. It also pairs each story with research papers, quizzes and learning roadmaps.

## Why I built it

Keeping up with tech releases takes hours every day, and so does posting regularly on LinkedIn. I wanted one tool that reads the news for me, writes a solid first draft, and helps me learn from what's happening at the same time.

## How it works

News sources → Research agent → Ranking agent → Analysis agent → Writer agent → Verification agent → Notification agent

- Research agent → collects fresh stories from tech RSS feeds and skips anything already covered
- Ranking agent → scores the stories and picks the most relevant ones
- Analysis agent → works out what each story means for software engineers
- Writer agent → drafts a LinkedIn post using Google Gemini
- Verification agent → checks the draft before it's saved
- Notification agent → sends the finished post to you by email or Telegram
- History database → stores past posts so the same story isn't covered twice

## Features

- Live news from Hacker News and arXiv across AI, cloud, DevOps, web development and cybersecurity
- LinkedIn post drafts written for an engineering audience
- Related arXiv research papers with authors and PDF links
- Quizzes on each news cycle with XP points, badges and a downloadable certificate
- Learning roadmaps that link each release to official courses from Google Cloud, AWS, DeepLearning.AI, NVIDIA and Microsoft
- Dashboard pages for news, trending topics, papers, posts, bookmarks, analytics and settings

## Tech stack

- Python and FastAPI → backend API and agent pipeline
- Google Gemini → post generation and analysis
- SQLAlchemy, PostgreSQL and SQLite → data and post history
- Next.js 14, React, TypeScript and Tailwind CSS → dashboard
- feedparser → RSS news ingestion
- Vercel and Render → deployment

## Run it locally

1. Clone the repository:
   `git clone https://github.com/2300090185/Linkedln-Ai-Agent-.git`
2. Copy `.env.example` to `.env` and add your own `GEMINI_API_KEY`
3. Start the frontend:
   `cd frontend` → `npm install` → `npm run dev`
4. Open http://localhost:3000

The backend dependencies are in `backend/requirements.txt`. Deployment steps for Vercel and Render are in DEPLOYMENT.md, and the API is described in API.md.

## Project structure

- agents → the six agents and the orchestration engine
- backend → FastAPI app, services and configuration
- frontend → Next.js dashboard
- news → RSS reader and feed manager
- database → schema, models and database access
- prompts → prompt templates for the writer, analysis and ranking agents

## Author

Built by N. C. Krishna Saran.
