# VELLORA E-book Studio

A local **digital publishing studio**: it guides the creation of e-books and other digital products in clear steps, from the idea to a finished PDF, with human approval at each stage.

🇧🇷 *Estúdio local de criação de e-books: do tema à exportação em PDF/DOCX, em etapas guiadas e com aprovação humana.*

> Personal project in active development. Showcase repository: documentation and screenshots only, the source code is kept private.

## What it does

- **Guided flow:** theme and audience → research → planning → content → design → finalize.
- **Research with verifiable sources:** a source only enters the references after it is checked, and unsourced claims are flagged. The app never invents sources.
- **AI-assisted writing without paid APIs**, with the result validated before it is used.
- **Quality control:** spelling, repeated phrases, readability, placeholder text, broken links and images without a license.
- **Editor:** tables, highlight boxes, quotes, cover and page templates, header/footer and version history.
- **Licensed images** and charts generated locally.
- **Export:** professional PDF, editable DOCX, separate cover and a ready-to-share package.
- **Product types:** e-book, practical guide, handout, planner and habit book, each with its own structure.

## Screenshots

Interface in Portuguese.

| | |
|---|---|
| ![Home](docs/screenshots/01-inicio.png) | ![My projects](docs/screenshots/02-meus-projetos.png) |
| **Home:** project overview and shortcuts | **My projects:** every title with status and cover |
| ![Create e-book](docs/screenshots/03-criar-ebook.png) | ![Templates](docs/screenshots/04-modelos.png) |
| **Create e-book:** step-by-step wizard | **Templates:** cover models |

## Tech stack

Python · Streamlit · SQLite · ReportLab · python-docx · Pillow · pytest

## Quality

Automated test suite with 38 test modules covering the core features and the screens.
