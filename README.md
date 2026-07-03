# FDE Diagnosis Agent

This is an open-source Enterprise AI Transformation Diagnosis Agent built with Astro, React, and an LLM backend. It assesses a company's readiness and generates a strategic roadmap.

## Setup

1. Copy `.env.example` to `.env.local`
2. Fill in the `LLM_API_KEY` and `LLM_API_BASE` for your preferred LLM provider.
3. Configure the Supabase database connection string in `SUPABASE_DB_URL`.

## Run

```bash
npm install
npm run dev
```

Visit `http://localhost:4321` to start the diagnosis chat.
