Открой README.md в Cursor и вставь это:

```markdown
# AI Outreach Agent

Researches companies, writes personalized cold emails, scores response chances, and tracks outreach — all in one web app.

**Live:** [web-production-3e872.up.railway.app](https://web-production-3e872.up.railway.app)

---

## What it does

- Researches a company using GPT before writing the email
- Generates personalized cold emails based on your profile
- Scores realistic response chance (0-100%) with honest reasoning
- Finds contact emails automatically via Hunter.io
- Tracks all outreach with status: pending → sent → replied

## Architecture

```
User Input → Company Research (GPT) → Email Generation (GPT) → Response Scoring (GPT)
                                                              → Email Finder (Hunter.io)
                                                              → Tracker (JSON storage)
```

## Stack

Python · Flask · OpenAI GPT-4o-mini · Hunter.io API · Railway

## Run locally

```bash
git clone https://github.com/YuriiLatush/outreach-agent
cd outreach-agent
pip install -r requirements.txt
cp .env.example .env  # add your keys
python day65.py
```

## Environment variables

```
OPENAI_API_KEY=
HUNTER_API_KEY=
```

## Results

- 60+ outreach emails generated
- Used daily for real job search in AI startups
- Deployed and running in production on Railway
```

Вставил?
