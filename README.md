# My LaTeX Resumes

This repository contains role-tailored, single-page, ATS-friendly LaTeX resumes sharing a unified style (`resume.sty`). A GitHub Actions workflow automatically compiles every `.tex` resume into a PDF whenever changes are pushed to `main`.

[![Compile All LaTeX Documents](https://github.com/manyan-chan/resume/actions/workflows/compile-resume.yml/badge.svg)](https://github.com/manyan-chan/resume/actions/workflows/compile-resume.yml)

## Role-Tailored Variants

| File | Target Role | Primary Focus |
| :--- | :--- | :--- |
| `resume_dev.tex` | Software Engineer | Backend, Python microservices, C# front-office trading software, FIX 4.4, PostgreSQL, CI/CD |
| `resume_ai.tex` | AI / Machine Learning Engineer | Applied AI (Gemini LLM API, TensorFlow/LSTM, NLTK NLP), Python ETL/data systems, MSc Financial Engineering |
| `resume_devops.tex` | DevOps & Site Reliability Engineer (SRE) | Linux/Unix, Windows Server, AWS EC2, CI/CD (Jenkins, TeamCity, GitHub Actions), RCA, ServiceNow/Jira |
| `resume_support.tex` | Front-Office Production & Trading Support | ION Platform BAU, FIX 4.4 connectivity, pricing/pre-trade risk RCA, IMM rolls, SQL/Shell & C# fixes |
| `resume_quant.tex` | Quantitative Developer | Derivatives pricing & algo execution, backtesting, SABR/NSS/LSTM projects, MSc Financial Engineering |
| `resume_data.tex` | Data & Analytics Engineer | Python ETL (Pandas, NumPy, Polars), PostgreSQL, Plotly Dash/Matplotlib, NPV/NII analytics, test automation |

Shared formatting and ATS-friendly layout macros live in `resume.sty`.

## How to Get the Latest PDFs

Compiled PDFs are not committed to Git; they are generated on every build by GitHub Actions:

1. Open the **Actions** tab of this repository.
2. Select the latest successful **Compile All LaTeX Documents** run.
3. Scroll to **Artifacts** and download **`compiled-pdfs`** (`.zip` containing all compiled `.pdf` resumes).

## Building Locally

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error resume_dev.tex
```

## Technology

- **LaTeX (`pdflatex` via `latexmk`)** with `texlive-latex-base`, `texlive-latex-recommended`, and `lmodern`.
- **GitHub Actions** (`.github/workflows/compile-resume.yml`) on `ubuntu-24.04`.