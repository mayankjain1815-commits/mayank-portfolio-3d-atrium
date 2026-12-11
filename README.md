# Mayank Jain — Portfolio (3D Atrium)

This repo hosts a **3D WebGL atrium portfolio** (built from the [3d-atrium-portfolio-template](https://github.com/pavanjoshi914/3d-atrium-portfolio-template) by Pavan Joshi), customized for **Mayank Jain**.

- **Local preview:** run `python3 serve.py` from the repo root and open `http://127.0.0.1:8779/` (SPA fallback enabled).
- **Content source:** `portfolio.config.json` (identity, about, and the 4 featured projects). Re-apply changes with `node scripts/apply-config.mjs` (run from repo root; the script patches the built assets in `assets/`).

## What's featured on the atrium landing page

The interactive scene highlights four featured items (configured in `portfolio.config.json`):

1. **OmniRoute** (TypeScript, Infrastructure) — unified AI proxy/router across 291 providers with fallback, quota pooling, and cost control.  
   https://github.com/mayankjain1815-commits/OmniRoute
2. **Strix** (Python, Security) — AI-powered security scanning for codebases/PRs in CI/CD.  
   https://github.com/mayankjain1815-commits/strix
3. **sih-main (SIH 2026)** (Python/XGBoost/FastAPI/React) — district-level weather forecast verification with SHAP explanations (problem statement 26079, MoES), national round (Smart India Hackathon 2026).  
   https://github.com/Bhushan2318/sih-main
4. **AI/ML Portfolio (source)** — eight self-contained AI/ML projects plus a Flask Word Atlas API, offline-first demos, tests, and upgrade paths to real APIs/feeds when configured.  
   https://github.com/mayankjain1815-commits/ai-ml-portfolio

> The template uses 4 visual slots (`btq`, `shield-tower`, `bynar`, `map`). The mapping above is the chosen featured set; the full public repo list is on GitHub.

## What stays from the AI/ML portfolio (backend + projects, not removed)

The previous **"Action Spiral"** landing page and the Flask **Word Atlas** backend are **not the homepage anymore**, but the code is still present in this repository for reference and local use:

- `backend/` — Flask API (`word_atlas`) with tests; see `backend/README.md`. Run with `cd backend && python -m word_atlas` (http://127.0.0.1:5110).
- `01-…/` through `08-…/` — the eight AI/ML project folders (voice assistant, crew engine, RAG studio, model watch, skill forge, GH activity forge, disaster watch, SENTINEL IoT).
- `docs/` — BUILD_SPEC.md and LEARNING_GUIDE.md.
- `.github/workflows/tests.yml` — CI for the Python suites.

These remain hosted and linked from the atrium About/project cards rather than deleted, so the full backend + project history is preserved.

## Contact

- **Email:** mayankjain1815@gmail.com  
- **GitHub:** https://github.com/mayankjain1815-commits  
- **Location:** Bangalore, India (timezone `Asia/Kolkata`)

## Run locally

Atrium frontend (main landing page):

```bash
# from repo root
python3 serve.py
# open http://127.0.0.1:8779/
```

Word Atlas backend (reference, still present):

```bash
cd backend && python -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python -m word_atlas        # http://127.0.0.1:5110
.venv/bin/python -m pytest -q         # offline tests
```

## Update personal info

Edit `portfolio.config.json`, then:

```bash
node scripts/apply-config.mjs
```

## Commit history

This repo is a clone of the original AI/ML portfolio with the frontend swapped to the 3D Atrium build. **All prior commits are preserved**, and the atrium changes are added on top — so the commit history stays continuous.

## License & attribution

- This customized site content: © Mayank Jain.
- 3D Atrium template: MIT (see `LICENSE` in this repo, originally from the template).
