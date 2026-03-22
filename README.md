# Agent Reliability Replay

## Problem
Agent failures are hard to debug due to missing event replay context.

## Solution
A JSONL event replay tool that reconstructs pre-failure context and proposes remediation hints.

## Quick start
```bash
python3 -m pip install -r requirements.txt || true
python3 src/main.py
```

## Why this exists
Built as part of a daily public effort to solve real agent reliability problems.
