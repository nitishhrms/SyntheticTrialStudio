# SynthTrial Studio

Constraint-aware synthetic EDC for clinical trials—featuring data generation (rules/LLM/generative), YAML edit checks, auto-repair, what-if efficacy simulation, RBQM site roll-ups, TMF helpers, SDTM export, and CSR draft generation—all in a single Streamlit app.

> Demo preset: **Solid Tumor (Immuno-Oncology)** with optional oncology AEs & ORR helper.  
> All data is **synthetic-only** (uploads are linted to block likely PHI).

## ✨ Highlights

- **Synthetic EDC generation**
  - Rules-based generator with clinical constraints
  - LLM generator (OpenAI) with schema-locked CSV and auto-repair loop
  - Generative MVN sampler (learns per Visit×Arm mean/cov from pilot/current data)
  - (Prototype) Diffusion DDPM tabular model (code scaffold included; Torch optional)

- **Quality & safety**
  - YAML **Edit Check Studio**
  - **Auto-repair** for range and logic fixes
  - **PHI lint** on uploads

- **Analysis & reporting**
  - Week-12 efficacy tiles (means, effect, SE, p-value)
  - **What-If simulator**
  - **RBQM dashboard**
  - **CSR Draft** generator
  - **SDTM VS export**

- **TMF helpers**
  - Investigator DB and SIV Log renderers
  - One-click **submission ZIP** packaging

## 🧱 Project structure

```
.
├─ app/
│  └─ app.py
├─ data/
├─ docs/
├─ README.md
└─ LICENSE
```

## 🛠️ Installation

```bash
git clone https://github.com/<you>/synthtrial-studio.git
cd synthtrial-studio
python -m venv .venv
source .venv/bin/activate
pip install -U pip
pip install -r requirements.txt
```

## 🚀 Run

```bash
streamlit run app/app.py
```

## 📦 Requirements

See `requirements.txt` for the dependency list.

## ⚠️ Disclaimer

This project is for **development/demo** only. Data is synthetic; do **not** use for clinical decision-making or patient care.
