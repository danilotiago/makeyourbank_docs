# makeyourbank

A reference payment system, built as a lab. A fictional bank where real engineering problems from payments, credit and fraud get reproduced, decided, measured and written down.

**The document is the deliverable. The code is the evidence.**

📖 **Docs site:** https://<SEU-USUARIO>.github.io/makeyourbank/

## Repository layout

```
docs/
  index.md            landing page, index of all cases
  cases/              long form: one engineering problem each
  decisions/          ADRs, one page per decision
  architecture/       C4 diagrams and NFRs
mkdocs.yml            site config and navigation menu
.github/workflows/    builds and publishes the site on push to main
```

## Running the docs locally

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Then open http://127.0.0.1:8000

## Publishing

Push to `main`. The workflow builds the site and deploys it to GitHub Pages.

One-time setup on GitHub: **Settings → Pages → Source: GitHub Actions**.

## Adding a case

1. Copy `docs/cases/case-template.md` to `docs/cases/NNN-short-title.md`
2. Add it to the `nav:` in `mkdocs.yml` and to the tables in `docs/index.md` and `docs/cases/index.md`
3. Write the ADR in `docs/decisions/` if the case produced a decision
4. Do not publish without the "How I proved it" section filled in

---

*Danilo Tiago. Not affiliated with, and not describing, any employer past or present.*
