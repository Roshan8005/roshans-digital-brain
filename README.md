> **Archived & Merged:** This repository has been merged into [SPECIAL-SENSE-AI](https://github.com/Roshan8005/SPECIAL-SENSE-AI) (`backend/`). Please follow active development there.

# roshans-digital-brain

Local-first modular AI brain kernel and FastAPI server inspired by human neuroanatomy.

[![CI](https://github.com/Roshan8005/roshans-digital-brain/actions/workflows/ci.yml/badge.svg)](https://github.com/Roshan8005/roshans-digital-brain/actions/workflows/ci.yml)
[![Security Scan](https://github.com/Roshan8005/roshans-digital-brain/actions/workflows/security.yml/badge.svg)](https://github.com/Roshan8005/roshans-digital-brain/actions/workflows/security.yml)
[![Release](https://img.shields.io/github/v/release/Roshan8005/roshans-digital-brain)](https://github.com/Roshan8005/roshans-digital-brain/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Why This Exists

Personal knowledge and AI memory should live on hardware you control rather than locked inside third-party cloud silos. This project explores a modular, local-first architecture for memory retrieval, safety guards, and API serving.

## What Works Today

**Status:** Active (`v1.0.0`)

- Modular neuroanatomy-inspired layout: `1_Cerebrum`, `2_Cerebellum` (`ingest_knowledge.py`, `memory_retrieval.py`), `3_Brainstem`, `4_Limbic_System` (`Amygdala/security_guard.py`), and `5_Diencephalon`.
- FastAPI server (`brain_server.py`, `production_app.py`) with `uvicorn` and `slowapi` rate limiting, plus CLI entrypoints (`brain_console.py`, `brain_kernel.py`, `transmit_signal.py`).
- Passing `pytest` suite (`tests/test_basic.py`) and GitHub Actions CI across Python 3.11–3.13.

## Quick Start

```bash
git clone https://github.com/Roshan8005/roshans-digital-brain.git
cd roshans-digital-brain
pip install -r requirements.txt
pytest
```

To run the local FastAPI server:

```bash
uvicorn brain_server:app --reload
```

## Tech Stack & Roadmap

- **Tech Stack:** Python 3.11+, FastAPI, Uvicorn, SlowAPI, pytest
- **Roadmap:** Expand integration tests for memory ingestion/retrieval and harden local storage persistence.

## Author & License

Built by **Roshan Kumar Sah** (`@Roshan8005`) — Radiologist & Independent Open-Source Builder in Bengaluru, India.  
Portfolio: [https://roshan8005.github.io](https://roshan8005.github.io) · GitHub: [https://github.com/Roshan8005](https://github.com/Roshan8005)

Licensed under the [MIT License](LICENSE).
