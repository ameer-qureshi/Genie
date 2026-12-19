# Genie: AI Coding Assistant

Genie is a chat-based assistant that generates React projects, writes their documentation, pushes them to GitHub and deploys them to AWS, all from plain-language requests.

This was my **Final Year Project** for the Bachelor in Artificial Intelligence at COMSATS (2025).

## Features

- **AI chat agent:** a LangGraph agent that decides when to answer and when to call a tool, with conversation history saved per user
- **Project generation:** describe an app and Gemini writes a React + Vite + Tailwind project, stored in Supabase along with a ZIP
- **Code explorer:** browse a generated project's files in the browser
- **Documentation generation:** creates a README and user manual for a generated project
- **GitHub automation (premium):** manage repositories, branches and files, and push generated projects to GitHub
- **AWS deployment (premium):** provisions an S3 website and a CodeBuild pipeline with Terraform, then builds and publishes the site
- **Accounts and billing:** GitHub or Google sign-in through Supabase, with Stripe Checkout for the premium plan
- **Admin dashboard:** view user counts, change user plans and edit pricing

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite 7, Tailwind CSS 3, Framer Motion, React Router 7 |
| Backend | Python, FastAPI, LangGraph, LangChain |
| AI models | Groq (chat, tool calling, documentation), Google Gemini 2.5 Flash (project generation) |
| Data and auth | Supabase (PostgreSQL, Storage, Auth) |
| Payments | Stripe Checkout and webhooks |
| Deployment tooling | Terraform, AWS S3, AWS CodeBuild |

## Architecture

```mermaid
flowchart LR
    User([User]) --> FE["React frontend"]

    FE -->|"REST and NDJSON stream"| API["FastAPI backend"]
    FE -->|"sign-in and profile"| SB[("Supabase<br/>Auth, PostgreSQL, Storage")]

    API --> Agent["LangGraph agent"]
    API -->|"checkout"| Stripe["Stripe"]
    Stripe -->|"webhook"| API
    API -->|"users, plans, project files"| SB

    Agent -->|"chat and tool calls"| Groq["Groq LLMs"]
    Agent -->|"conversation checkpoints"| SB
    Agent --> Tools["Agent tools"]

    Tools -->|"generate project"| Gemini["Google Gemini"]
    Tools -->|"write docs"| Groq
    Tools -->|"store projects"| SB
    Tools -->|"repos, branches, files"| GitHub["GitHub API"]
    Tools -->|"Terraform"| AWS["AWS S3 and CodeBuild"]
```

Each chat message goes to the agent, which can call tools in a loop before it replies. The user's plan decides which tools the model is given: GitHub and AWS tools are premium only.

## Project Structure

```
.
├── backend/     FastAPI API, LangGraph agent, tools and Terraform config
├── frontend/    React single-page app
└── docs/        Screenshots
```

More detail: [backend/README.md](backend/README.md) and [frontend/README.md](frontend/README.md).

## Setup

### Requirements

- Python 3.11+
- Node.js 20.19+ or 22.12+
- A Supabase project, and API keys for Groq and Google Gemini
- A Stripe account in test mode, for billing
- Terraform and an AWS account, only for the deployment feature

### 1. Supabase

1. Enable the GitHub and/or Google provider under Authentication, and allow the redirect URL `http://localhost:5173/auth/callback`.
2. Create the `user_profiles` and `pricing_plans` tables described in the [backend README](backend/README.md#database).
3. Create a storage bucket named `generated_projects`.

### 2. Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env          # then fill in your keys
uvicorn api:app --reload --port 8000
```

The API runs at `http://localhost:8000`, with interactive docs at `/docs`.

### 3. Frontend

Create `frontend/.env.local`:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_API_BASE_URL=http://localhost:8000
```

Then, in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

## Screenshots

### Landing page

![Landing page](docs/screenshots/landing.png)

## License

Released under the [MIT License](LICENSE). Copyright (c) 2025 Muhammad Ameer Qureshi.
