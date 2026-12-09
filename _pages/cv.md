---
layout: archive
title: "CV"
description: "CV of Arshia Razavi: Full Stack Software Engineer at AltaML, M.Sc. in Physics from the University of Calgary, B.Sc. in Physics from Sharif University of Technology, IPhO 2017 Silver Medal."
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

<p><a class="btn" href="/pdfs/Arshia_Razavi_CV.pdf">Download PDF</a></p>

Physics M.Sc. graduate (2026) who applies stochastic modeling, simulation and machine learning to large datasets in Python and SQL. I build and evaluate data and AI systems at AltaML.

## Experience

### Full Stack Software Engineer · [AltaML](https://www.altaml.com)
<p class="cv-meta">Apr 2026 – Present · Alberta, Canada · Python, FastAPI, PostgreSQL, LLMs, GCP, Azure, Next.js</p>

* Led a model migration for an LLM classifier, backed by an evaluation harness. The new model dropped to 98.0% because of a prompt weakness. I fixed it and restored 99.7% exact match on 397 files.
* Built a borrower portal for a lending platform that collects and validates financial documents: Next.js frontend, FastAPI + PostgreSQL backend, secure authentication and configurable validation rules.
* Found out which campaign objective/optimization pairs Meta's API accepts by testing them against the live API. This unblocked pairs our validation had wrongly rejected. Also added spend-share metrics to optimization recommendations.

### Associate Machine Learning Developer (Intern) · [AltaML](https://www.altaml.com)
<p class="cv-meta">Sep 2025 – Apr 2026 · Alberta, Canada · Python, FastAPI, SQL, pandas, GPT-4o, Arize, Azure · 42 merged PRs</p>

* Raised LLM extraction accuracy on financial spreadsheets from 46% to 88% field-level correctness. The fix was feeding cached formula values (openpyxl) into GPT-4o prompts, and I measured each change with Arize evaluation runs.
* Built a deterministic numeric-comparison engine for financial variance checks (tolerance-based equality, threshold flags, 49 unit tests). It feeds an automated DOCX reporting pipeline.
* Developed FastAPI/SQL backend services for a document-review platform. I replaced one query per assessment with a single bulk aggregate query and added batch processing that rolls back on failure.

### Physics Data Analyst · Turing
<p class="cv-meta">Aug 2025 – Dec 2025 · Remote</p>

* Designed physics problem datasets aimed at known reasoning failure modes in Gemini.

## Education

### M.Sc. Physics · [University of Calgary](https://www.ucalgary.ca)
<p class="cv-meta">Completed Jul 2026 · Supervisor: Prof. <a href="http://javierorlandi.com">Javier Orlandi</a></p>

Thesis: [*Learning and Stabilizing Memories in Recurrent Spiking Neural Networks*](/publication/2026-07-06-msc-thesis). I simulated spiking networks and analyzed large-scale Allen Institute neural recordings (AllenSDK, Python).

### B.Sc. Physics · [Sharif University of Technology](https://en.sharif.edu)
<p class="cv-meta">2017 – 2022 · Tehran, Iran</p>

Thesis: *Hybrid-Type Synchronization Transitions in Complex Networks*.

## Skills

* **Quantitative:** probability, stochastic processes, statistical inference, time-series analysis, Monte Carlo
* **Programming:** Python (NumPy, pandas, SciPy, scikit-learn), SQL, C++, MATLAB, Excel
* **ML & data:** regression, classification, optimization, PyTorch, LLM evaluation (Arize, MLflow)
* **Cloud & tools:** Azure, GCP, AWS, Docker, FastAPI, Next.js, PostgreSQL, Git, GitHub Actions, LaTeX
* Currently studying for CFA Level I

## Honors & awards

* Second place and $13,000 USD prize, [QHack 2026](/posts/qhack-2026/) quantum coding championship (Xanadu), team QuanTech, out of about 1,700 teams from 113 countries
* Silver Medal, International Physics Olympiad ([IPhO 2017](https://ipho-unofficial.org/timeline/2017/individual))
* Gold Medal, Iranian National Physics Olympiad, 2016–17
* Winner, [QAI Ventures GenQ Hackathon 2025](/posts/genq-2025/) (Calgary edition): quantum reservoir computing for load forecasting (2025)
* Alberta Graduate Excellence Scholarship (CAD 11,000), plus University of Calgary and Sharif tuition awards (2017–2025)
