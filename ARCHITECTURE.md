# NeuralPilot System Architecture

## Overview
A multi-agent system running on Raspberry Pi 5, orchestrated by Alfred. All agents use Groq Llama 4 Scout via the Groq API. Claude models will be added for Nia, Taylor, and Smith when the Anthropic API key is configured.

## Agent Roster
| Agent  | Model              | Team             | Purpose                                               |
|--------|--------------------|------------------|-------------------------------------------------------|
| Alfred | Groq Llama 4 Scout | Core             | CEO interface, orchestrator, workflow enforcer        |
| Bob    | Groq Llama 4 Scout | Agent Management | Builds, customizes, and deploys agents                |
| Paige  | Groq Llama 4 Scout | Agent Management | Documents all activity, commits to GitHub             |
| Nia    | Groq Llama 4 Scout | News             | Daily Middle East news briefing via Telegram          |
| Scout  | Groq Llama 4 Scout | Job Hunt         | Finds job listings matching criteria                  |
| Bond   | Groq Llama 4 Scout | Job Hunt         | Gathers raw research on company, role, hiring manager |
| Taylor | Groq Llama 4 Scout | Job Hunt         | Tailors resume per role using Bond's research         |
| Smith  | Groq Llama 4 Scout | Job Hunt         | Writes personalized application email from Taylor     |

## Infrastructure
- Hardware: Raspberry Pi 5
- OS: Debian 12 (Bookworm)
- Agent Framework: OpenClaw 2026.3.24
- LLM Provider: Groq (llama-4-scout-17b-16e-instruct)
- Channel: Telegram (@Alfred_27Bot)
- Memory: GitHub (this repo)

## Workspace Structure
Each agent has a workspace at ~/.openclaw/workspace-{agent}/ containing:
- SOUL.md — identity, purpose, rules
- STATUS.md — current status, updated after every task (except Alfred)
- MEMORY.md — long-term memory (Nia, Scout, Taylor only)
- RESUME.md — Rayan's resume (Taylor only)

## Phase 2 (Pending)
- Dev, QA Lead, QA agents for Candor website development
- Anthropic API integration for Nia, Taylor, Smith
