# GenAI_Zero_to_Hero
Companion codebase for "GenAI: Zero to Hero" by Uzma Akhtar — 12 chapters of tested Python labs covering multi-tenant FastAPI + Postgres RLS, Hybrid RAG (pgvector 1.0 + BM25 + RRF), LangGraph 1.3+, MCP v2 security, guardrails &amp; offline pytest suites.
# GenAI: Zero to Hero — Production Companion Repository

[![CI Gate](https://github.com/Uzmaakhter110/GenAI_Zero_to_Hero/actions/workflows/ci.yml/badge.svg)](https://github.com/Uzmaakhter110/GenAI_Zero_to_Hero/actions/workflows/ci.yml)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Uzmaakhter110/GenAI_Zero_to_Hero/blob/main/GenAI_Zero_to_Hero_Colab_Builder.ipynb)
![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-0B132B?style=flat&logo=python&logoColor=E2B842)
![Package Manager: uv](https://img.shields.io/badge/Package%20Manager-uv-0284C7?style=flat)
![Offline Tests](https://img.shields.io/badge/pytest-13%20Suites%20Offline-15803D?style=flat)
![Stack](https://img.shields.io/badge/Stack-FastAPI%20%7C%20pgvector%201.0%20%7C%20LangGraph%20%7C%20MCP%20v2-B45309?style=flat)

**Author:** Uzma Akhtar — *Full Stack (RAG, Agentic) AI/ML Engineer*

Official companion codebase for ***GenAI: Zero to Hero*** — built around a single engineering rule: **algorithmic discipline, rigorous validation harnesses, and deterministic guardrails always beat brute-force compute scaling.**

This repository contains **40 structured files across 12 chapter modules**, PostgreSQL 17 + `pgvector 1.0.0` migrations (`FORCE RLS` + tenant list partitioning), Docker Compose (PostgreSQL + Arize Phoenix), pre-configured VS Code `F5` debug profiles, GitHub Actions CI, offline cost/capacity calculators, deterministic micro-benchmarks, and **13 automated `pytest` suites that run 100% offline with $0 API spend**.

---

## Quickstart

### Option A: Local Setup in VS Code (Recommended — Under 5 Minutes)

```bash
git clone [https://github.com/Uzmaakhter110/GenAI_Zero_to_Hero.git](https://github.com/Uzmaakhter110/GenAI_Zero_to_Hero.git)
cd GenAI_Zero_to_Hero
uv sync --dev
cp .env.example .env

# Run all 13 offline test suites
uv run pytest -v

# Run Chapter 11 calculators & micro-benchmarks
uv run python -m genai_z2h.ch11_benchmarks.run_benchmarks

# Launch Chapter 12 interactive interview drill
uv run python -m genai_z2h.ch12_interview.drill_cli --chapter 9

# Open in VS Code (press F5 to debug FastAPI, benchmarks, or pytest)
code .
