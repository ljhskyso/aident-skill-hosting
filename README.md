# Aident SKILL.md — Universal Agent Setup

This repo hosts the canonical SKILL.md for Aident AI, designed so any AI agent can autonomously configure the Aident connection by fetching `https://aident.ai/SKILL.md` (via GitHub Pages as proof of concept).

## Quick Test

```bash
curl -s https://ljhskyso.github.io/aident-skill-hosting/SKILL.md | head -5
```

## How It Works

An agent receives the instruction "set up aident.ai/SKILL.md", fetches this file, and follows PATH A (MCP) or PATH B (REST) to auto-configure.

## Goal

This SKILL.md should be hosted at `https://aident.ai/SKILL.md` so the canonical URL works. See the PR to [Aident-AI/aident-skill](https://github.com/Aident-AI/aident-skill).
