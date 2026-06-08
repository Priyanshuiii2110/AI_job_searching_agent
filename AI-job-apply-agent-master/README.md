# Windows-ai-job-apply-agent 🤖

**Windows-ai-job-apply-agent** is an automated LinkedIn Easy Apply bot written in Python. It conducts job searches, fills in application forms, tailors resumes using job details, and submits applications at scale with minimal user intervention.

---

## Table of Contents
1. [Quick start](#quick-start)
2. [Install](#install)
3. [Configuration](#configuration)
4. [Running](#running)
5. [Features](#features)
6. [Documentation](#documentation)
7. [Contributing](#contributing)
8. [Files of interest](#files-of-interest)

---

## Quick start
1. Update the configuration files in the `config/` directory (see below).
2. Create a virtual environment and install dependencies.
i.e: requirements.txt
3. Launch the bot:
   ```bash
   python runAiBot.py
   ```

## Install
- **Requirements:** Python 3.10+ and Google Chrome.
- Create an isolated environment:
  ```bash
  python -m venv .venv
  source .venv/bin/activate
  pip install -r requirements.txt
  ```
- Alternatively, install core packages quickly:
  ```bash
  pip install undetected-chromedriver pyautogui setuptools openai flask-cors flask
  ```
- If `stealth_mode = True` in `config/settings.py`, a separate Chromedriver is optional. Otherwise, download a matching Chrome for Testing binary: https://googlechromelabs.github.io/chrome-for-testing/

## Configuration
Edit the following files to personalize the agent:
- `config/personals.py` – Your name, contact info, and other personal details.
- `config/questions.py` – Answers to common application questions and default resume path.
- `config/search.py` – Job search filters and preferences.
- `config/secrets.py` – LinkedIn login credentials and an optional OpenAI API key. Leave blank to reuse an existing browser profile.
- `config/settings.py` – Control timings, stealth behavior, background mode, etc.

## Running
```bash
python runAiBot.py
```

For a lightweight web UI showing applied job history:
```bash
python app.py
# then browse to http://localhost:5000
```

## Features
- Automated LinkedIn Easy Apply workflow.
- Auto-fill forms and answer questions from `config/questions.py`.
- Resume tailoring powered by OpenAI (API key required).
- Robust selectors and performance utilities located under `modules/`.
- Optional stealth mode and background operation.

## Documentation
Full documentation and optimization guides are located in the `docs/` directory:  
- [Documentation index](docs/DOCUMENTATION_INDEX.md)  
- [Getting started with optimizations](docs/OPTIMIZATION_START_HERE.md)

## Contributing
- Fork the repository and submit pull requests against the `community-version` branch.
- Adhere to existing code style, docstring conventions, and configuration validation rules.

## Files of interest
- `runAiBot.py` – Entry point for the bot.
- `app.py` – Simple Flask UI for viewing application history.
- `config/` – User-editable settings files.
- `modules/` – Core logic, helpers, and optimization code.

Enjoy using **Windows-ai-job-apply-agent**! Feel free to open issues, suggest improvements, or extend the functionality.