# VELLORA E-book Studio

A local **digital publishing studio**: plan, research, write, review, lay out and export e-books (and similar digital products) in guided steps, with human approval at each stage.

🇧🇷 *Estúdio local de criação de e-books: planejamento, pesquisa com fontes verificáveis, capítulos, controle de qualidade e exportação em PDF/DOCX.*

> Showcase repository: documentation only, the source code is kept private. Personal project in active development; not a commercial product.

## What it does

- **Guided flow:** theme and audience → editorial plan (approved by the user) → chapters → editor → quality report → export.
- **Research with real sources:** free searches (OpenAlex, Crossref, Europe PMC, Wikipedia). A source only goes into the references after it is checked (confirmed DOI or a working link); unsourced claims are marked "unverified". The app never invents sources.
- **Assisted writing without paid APIs:** the app generates a structured briefing; the author takes it to an AI assistant and imports the result back, where it is validated.
- **Quality control:** spelling (offline), repeated phrases, readability, placeholder text, citations without sources, broken links and images without a license.
- **Editor:** tables, highlight boxes, quotes, cover templates, page templates, header/footer and numbering, version history per section.
- **Images with license:** searches open banks (Openverse, Wikimedia Commons), keeps author, license and link, and rejects licenses that forbid commercial use; charts and diagrams are generated locally.
- **Export:** professional PDF, editable DOCX, separate cover and a ZIP package with everything.
- **Product types:** e-book, practical guide, workbook and planner, each with its own structure.

## Architecture

- Business rules in `core/` (about 40 modules: cover, PDF, DOCX, AI, quality, sources, backup...), UI in `telas/` that only displays and receives input.
- SQLite for the prototype; `core/ia.py` and `core/pesquisa.py` are the swap points for future providers.
- Design principle: *never fake research*. Without internet or in test mode, the app says so.

## Tech stack

Python · Streamlit · SQLite · ReportLab · python-docx · Pillow · pypdfium2 · matplotlib · pyspellchecker · pytest

## Quality

Test suite with 38 test modules covering the core modules and the screens.

## Documentation

Vision, technical plan and development phases are documented in the private project (Portuguese).
