# Local AI Gateway with Semantic Routing

---

## Architecture

- **Frontend:** [OpenWebUI](https://github.com/open-webui/open-webui) (Port 3000)
- **Router & Gateway:** [LiteLLM](https://github.com/BerriAI/litellm) (Port 4000)
- **Local Engine:** [vLLM](https://github.com/vllm-project/vllm) (Port 8000)
- **Observability:** PostgreSQL (Tracks routing logs and token costs)

---

## Quick Start Setup

### 1. Clone the repository

```bash
git clone https://github.com/akozma0/litellm-routing.git
cd https://github.com/akozma0/litellm-routing.git
```

### 2. Configure your Environment Variables

Create the following .env file in the root folder:

```bash
# --- API KEYS ---
GEMINI_API_KEY=
GROQ_API_KEY=

# --- LITELLM ADMIN PASSWORD ---
LITELLM_MASTER_KEY=

# --- DATABASE CREDENTIALS ---
POSTGRES_USER=
POSTGRES_PASSWORD=
POSTGRES_DB=

```

### 3. Spin up the Stack

Make sure Docker is running, then boot the environment:

```bash
docker compose up -d
```

> **Note:** On the first run, vLLM will take a few minutes to download the local SmolLM model weights.

### 4. Access the Interfaces

- **Chat Interface (OpenWebUI):** http://localhost:3000
- **Routing Dashboard (LiteLLM):** http://localhost:4000/ui  
  _(Log in with your username: `admin` and password: `LITELLM_MASTER_KEY`)_

---

## Semantic Routing (`semantic_routes.json`)

### What it does

When you send a message to **Auto**, LiteLLM passes your prompt to an embedding model (`gemini-embedding-001`). This model converts your sentence into math to figure out what you are asking. It compares your prompt against the categories defined in `litellm/semantic_routes.json` and routes the request to the specialized model.

### How to tweak it

Open `litellm/semantic_routes.json`. You will see an array of routes.

To teach the router a new trick, simply add a new route block. Give it the name of the target model (from your `config.yaml`) and provide 3 to 5 example phrases (utterances).

#### Example: Adding a specialized route for Creative Writing

```json
{
  "name": "gemini-flash",
  "description": "Creative Writing and Brainstorming",
  "utterances": [
    "write a poem about",
    "give me 5 ideas for a blog post",
    "help me write an email to my boss",
    "draft a short story"
  ],
  "score_threshold": 0.5
}
```

- **score_threshold (0.0 to 1.0):** This is how strict the matching is.  
  `0.5` is a good default. If you set it to `0.9`, the user's prompt must be an almost exact match to your utterances.

### Fallbacks

If a prompt doesn't match any of your categories, it is safely routed to the `auto_router_default_model` defined in `litellm/config.yaml`.

### Applying changes

Whenever you update `semantic_routes.json`, restart the LiteLLM container:

```bash
docker compose restart litellm
```
