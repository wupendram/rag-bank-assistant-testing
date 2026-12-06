# AGENTS.md

## Purpose

This repo tests a fictional bank's customer help assistant, a RAG application over a synthetic document set. It holds evals with confidence intervals, a calibrated judge, red teaming, Playwright UI tests and an evidence pack.

## Stack

- Python, managed with uv, for the application
- Node for promptfoo and Playwright (TypeScript)

## Rules

- Use synthetic data only.
- Never commit real bank or client material, or any secrets (API keys, tokens, `.env` files).
- Write in British English.
- Don't create CLAUDE.md or CLAUDE.local.md; this file is the only instruction file.
