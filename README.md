# AI field map

A three-page static reference for how the AI field is structured — what sits under what, written for someone orienting themselves before choosing a specialisation.

**Live:** `https://<username>.github.io/<repo-name>/`

## Pages

| File | Page | What it is |
|---|---|---|
| `index.html` | Visual map | Searchable card grid of every term, filterable by discipline |
| `ai-field-notes.html` | Full breakdown | The same structure written out as prose, with a contents rail |
| `ai-field-examples.html` | Examples | 28 real products taken apart, each piece tagged by discipline |

## The four families

Every term and every example is tagged into one of these:

- **Make models** — machine learning, deep learning, training
- **Use models** — RAG, agents, LangGraph, applied LLM engineering
- **Answer questions** — data science, statistics, analytics
- **Keep it running** — MLOps, serving, monitoring

Page three adds a fifth tag, **not AI at all**, for the parts of famous "AI products" that are plain algorithms.

## Deploying

No build step, no dependencies. Static HTML, CSS and vanilla JS in three files.

1. Push these files to the repository root
2. Settings → Pages → Source: *Deploy from a branch* → `main` → `/ (root)`
3. Live in about a minute

## Notes

- The three files link to each other by relative filename — keep them in the same directory
- Fonts load from Google Fonts; everything else is self-contained
- All three pages print cleanly to PDF
