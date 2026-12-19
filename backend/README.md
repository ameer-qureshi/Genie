# Genie Backend

FastAPI service that runs the Genie chat agent and its tools, and handles projects, billing and admin features. See the [main README](../README.md) for an overview of the whole project.

## Tech Stack

| Area | Technologies |
|---|---|
| API | FastAPI, Uvicorn |
| Agent | LangGraph, LangChain, Groq |
| Project generation | Google Gemini 2.5 Flash |
| Data | Supabase PostgreSQL and Storage |
| Payments | Stripe |
| GitHub | PyGithub |
| Deployment | Terraform, AWS S3, AWS CodeBuild |

## Setup

Requires Python 3.11+.

```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env          # then fill in your keys
uvicorn api:app --reload --port 8000
```

The API runs at `http://localhost:8000`, with interactive docs at `/docs`.

### Environment variables

| Variable | Purpose |
|---|---|
| `SUPABASE_DB_URI` | PostgreSQL connection string (required at startup) |
| `SUPABASE_URL`, `SUPABASE_KEY` | Supabase project URL and anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Uploads generated projects to Storage |
| `GROQ_API_KEY` | Access to Groq models |
| `GROQ_CHAT_MODEL`, `GROQ_TOOL_MODEL` | Models for summarizing context and for chat with tools |
| `MODEL_SUMMARIZER`, `MODEL_DOCGEN` | Groq models for documentation generation |
| `GOOGLE_API_KEY` | Gemini project generation |
| `STRIPE_SECRET_KEY_TEST`, `STRIPE_TEST_PRICE_ID`, `STRIPE_WEBHOOK_SECRET_TEST` | Stripe test-mode billing |
| `FRONTEND_BASE_URL` | Where Stripe returns the user after checkout |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION` | AWS deployments |
| `TERRAFORM_PATH` | Path to the Terraform executable |

### Database

LangGraph creates its checkpoint tables at startup. These two tables in the `public` schema must be created by hand:

| Table | Columns used by the app |
|---|---|
| `user_profiles` | `id` (the Supabase auth user ID, unique), `email`, `plan` (`free` or `premium`), `role` (`user` or `admin`), `stripe_customer_id`, `stripe_subscription_id`, `created_at`, `updated_at`, `last_login_at` |
| `pricing_plans` | `id`, `name`, `stripe_price_id`, `monthly_price_label`, `description`, `is_active`, `created_at`, `updated_at` |

The premium plan is the `pricing_plans` row named `premium`. To make someone an admin, set their `role` to `admin`.

Generated projects are stored in a bucket named `generated_projects`. The backend reads it using `SUPABASE_KEY`, so that key needs permission to list and download its files.

### Stripe webhooks

To test billing locally with the Stripe CLI:

```bash
stripe listen --forward-to localhost:8000/billing/webhook
```

## Project Structure

```
backend/
├── api.py                          App entry point: chat, threads and uploads
├── agent.py                        LangGraph graph and checkpointing
├── projects.py                     File tree and file content of generated projects
├── billing.py                      Stripe checkout and webhook
├── admin.py                        Admin endpoints and public pricing
├── db_utils.py                     Database connection and plan helpers
├── requirements.txt
├── .env.example
└── utils/
    ├── nodes.py                    Chat node: prompt, context summarizing, tool binding
    ├── tools.py                    Agent tools for projects, docs, GitHub and AWS
    ├── code.py                     Project generation with Gemini
    ├── doc_gen_functionality.py    README and user manual generation
    ├── supabase_iteration.py       Reads project files from Storage
    ├── state.py                    Graph state types
    └── main.tf, variables.tf       Terraform config for S3 and CodeBuild
```

## API Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/chat/stream` | Send a message; the reply is returned as NDJSON events |
| GET | `/threads` | List a user's threads |
| POST | `/threads` | Create a thread |
| PATCH | `/threads/{thread_id}/title` | Rename a thread |
| GET | `/threads/{thread_id}/messages` | Get a thread's messages |
| POST | `/uploads` | Upload and unpack a project ZIP |
| GET | `/projects/{project_id}/file-tree` | File tree of a generated project |
| GET | `/projects/{project_id}/file-content` | Content of one file |
| POST | `/billing/create-checkout-session` | Start a Stripe checkout |
| POST | `/billing/webhook` | Receive Stripe events |
| GET | `/pricing` | Active premium plan |
| GET | `/admin/users` | List users (admin) |
| PATCH | `/admin/users/{user_id}/plan` | Change a user's plan (admin) |
| GET | `/admin/metrics` | User and plan counts (admin) |
| GET | `/admin/pricing` | List pricing plans (admin) |
| PATCH | `/admin/pricing/{plan_id}` | Edit a pricing plan (admin) |
| GET | `/healthz` | Health check |

## Agent Tools

| Plan | Tools |
|---|---|
| Free and premium | Generate a React project, list generated projects, generate project documentation |
| Premium only | GitHub repository, branch and file operations, push a project to GitHub, deploy a React site to AWS |

## License

[MIT](../LICENSE)
