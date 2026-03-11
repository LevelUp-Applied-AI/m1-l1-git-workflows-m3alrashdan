
# Hospital Admission Records Analysis

## Team Members

- Mousa Alrashdan (Data Engineer)

-Momen Hamza (AI Engineer)

---

## Project Overview

This project analyzes hospital admission records to identify patterns in patient admissions,

length of stay, and readmission rates. The analysis is designed for hospital administrators

and clinical teams to support data-driven decisions about resource allocation and patient care.

The output will be a set of cleaned datasets and exploratory visualizations summarizing key trends.

---

## Data Sources

This project uses hospital admission records data in CSV format.

> **Note:** Data is not tracked in this repository. See the setup instructions below

> for how to obtain and place the data files before running any analysis.

Expected data location:

```

data/raw/admissions.csv

```

---

## Setup Instructions

### 1. Clone the repository

```bash

git clone <repo-url>

cd m1-l1-git-workflows-m3alrashdan
```

### 2. Create a virtual environment
```bash
python -m venv .venv
```

### 3. Activate the virtual environment

| Platform | Command |
|----------|---------|
| Mac / Linux | `source .venv/bin/activate` |
| Windows Git Bash | `source .venv/Scripts/activate` |
| Windows CMD | `.venv\Scripts\activate.bat` |
| Windows PowerShell | `.venv\Scripts\Activate.ps1` |

### 4. Install dependencies and verify
```bash
pip install -r requirements.txt
python test_environment.py
```
`test_environment.py` should print `Environment OK` when setup is correct.

### 5. Or use the automated setup script (Mac/Linux/Git Bash only)
```bash
./setup.sh
```
Expected output: `Setup complete.`

---

## Project Structure
```
m1-l1-git-workflows-m3alrashdan/
├── README.md             — Project overview and setup instructions
├── CHANGELOG.md          — Record of notable changes
├── AGENTS.md             — AI contribution policy
├── requirements.txt      — Python dependencies
├── setup.sh              — Automated environment setup script
├── test_environment.py   — Environment validation
├── .gitignore            — Files excluded from version control
├── tests/                — Automated tests
└── data/                 — Data directory (contents not committed to Git)
    └── raw/              — Original unmodified data files
```

---

## Contributing
- **Branch naming:** `feature/`, `setup/`, `fix/`
- **PR process:** Open a PR to `main` for all changes — do not merge your own PR
- **Commit messages:** Imperative mood, 50 characters or less (e.g. `Add setup.sh`)
- **Windows note:** `setup.sh` runs in Git Bash only. On CMD or PowerShell, run the commands manually in sequence.
