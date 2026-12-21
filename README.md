# Job Search Automation with n8n and Local Ollama Inference

Self-hosted n8n fetches remote job listings each morning and scores them against a candidate profile. Ollama runs Llama 3.1 8B on the same host. n8n sends the job details and the profile's skills, salary expectation, and preferred industries to Ollama over the Docker network at `http://ollama:11434`.

The workflow uses three external services:

- **Decodo** receives an authenticated request to fetch `https://remoteok.com/api` with fixed scraping options. The request contains no candidate profile fields.
- **Google Sheets** stores the `Candidate Profile` tab that n8n reads. For jobs scoring above 50, n8n writes the title, company, location, job URL, fit score, matched and missing skills, reason, recommendation, and scoring timestamp to `Job Output`. It matches existing rows by job URL.
- **Gmail** receives the configured recipient address and sends a notification for each qualifying job. The email includes the title, company, location, job link, fit score, recommendation, reason, and matched and missing skills.

The Sheets results and Gmail notifications contain profile-derived information, including the skill comparisons and scoring reason.

![Stack](https://img.shields.io/badge/orchestration-n8n-EA4B71)
![LLM](https://img.shields.io/badge/LLM-Ollama%20(Llama%203.1)-000000)
![Docker](https://img.shields.io/badge/runtime-Docker%20Compose-2496ED)
![Privacy](https://img.shields.io/badge/AI-100%25%20local-3FB950)
![License](https://img.shields.io/badge/license-MIT-blue)

---

##  What it does

Instead of manually searching job boards every day, this workflow:

-  **Triggers daily** on a schedule (n8n Cron).
-  **Fetches job listings** via the Decodo Scraping API.
-  **Scores each job 0–100** against my candidate profile using a **local Ollama model** acting as a professional recruiter (returns structured JSON).
-  **Filters** to keep only matches with `fit_score > 50`.
-  **Logs results to Google Sheets** (de-duplicated by job URL).
-  **Emails me** each qualifying match with the score, reasoning, and apply link.

---

##  Architecture

```mermaid
flowchart LR
    A[ Daily Cron Trigger] --> B[ Load Candidate Profile<br/>Google Sheets]
    B --> C[ Fetch Jobs<br/>Decodo API]
    C --> D[ Prepare Jobs<br/>Code node]
    D --> E[ Score Job<br/>Ollama Chat Model]
    E --> F[ Parse JSON<br/>Code node]
    F --> G{fit_score > 50?}
    G -- yes --> H[ Save to Google Sheets]
    H --> I[ Gmail Notification]
    G -- no --> X[discard]
```

The two services run as containers on a shared Docker bridge network, so n8n reaches the model privately at `http://ollama:11434`:

```mermaid
flowchart TB
    subgraph Docker[" Docker Compose (jobnet bridge)"]
        N[n8n :5678] -->|http://ollama:11434| O[Ollama :11434]
    end
    User([You]) -->|localhost:5678| N
```

---

##  Tech stack

| Layer | Tool |
|---|---|
| Orchestration | **n8n** (self-hosted) |
| Local AI / LLM | **Ollama** running **Llama 3.1 8B** |
| Containerization | **Docker Compose** (WSL2 on Windows 11) |
| Data acquisition | **Decodo** Scraping API |
| Storage | **Google Sheets** |
| Notifications | **Gmail** |

---

##  Quick start

```bash
# 1. Clone
git clone https://github.com/<your-username>/local-ai-job-search.git
cd local-ai-job-search

# 2. (optional) set your timezone
cp .env.example .env      # then edit TZ

# 3. Start the stack
docker compose up -d

# 4. Pull the model into Ollama (one time)
docker exec -it ollama ollama pull llama3.1:8b

# 5. Open n8n and import the workflow
#    http://localhost:5678  →  Workflows → Import from File → job-search-workflow.json
```

Full, beginner-friendly instructions (credentials, Google Sheets, troubleshooting) are in **[SETUP-GUIDE.md](SETUP-GUIDE.md)**.

---

##  Repository contents

| File | Purpose |
|---|---|
| `docker-compose.yml` | Spins up n8n + Ollama on a shared network |
| `job-search-workflow.json` | The importable n8n workflow |
| `ollama-system-prompt.txt` | The recruiter system prompt (strict JSON output) |
| `SETUP-GUIDE.md` | Detailed step-by-step setup + troubleshooting |
| `.env.example` | Sample configuration |

>  **Security:** No credentials are stored in this repo. n8n keeps API keys/OAuth tokens encrypted inside its own Docker volume (`n8n_data`, gitignored). The workflow JSON contains only placeholder credential references.

---

##  What I learned building this

- **Container networking:** why `localhost` fails between containers and how a shared Docker bridge + service-name DNS (`http://ollama:11434`) solves it.
- **Running LLMs locally** with Ollama and wiring them into n8n's LangChain nodes instead of a paid API.
- **Prompt engineering for structured output** — forcing a local model to return clean, parseable JSON for a downstream filter.
- **Debugging real integration auth**: Google Sheets OAuth account mismatches, and HTTP Basic auth formatting for a third-party scraping API.
- **Designing an idempotent pipeline** — de-duplicating by job URL so re-runs don't create duplicates.

---

##  Possible next steps

- "Only notify me about **new** jobs" de-duplication layer.
- Multiple job sources / search queries.
- A small dashboard summarizing scores over time.
- Swap in a smaller model (`llama3.2:3b`) for low-resource machines.

---

##  License

MIT — see [LICENSE](LICENSE). Built with n8n + Ollama + Decodo + Google Sheets + Gmail.
