# Incident Timeline Intelligence Desk

Incident responders need searchable timelines that compress evidence, context, and next actions into one workspace.

Inspired by [google/timesketch](https://github.com/google/timesketch).

## What is included

- Production-style FastAPI app scaffold
- 3D GitHub Pages landing page
- Upstream issue and pull request review memo
- Docker, Compose, CI, and smoke test

## Run locally

```bash
pip install -r requirements.txt
uvicorn src.app.main:app --reload
```

## Pages target

`https://r-behera.github.io/incident-timeline-intelligence-desk/`
