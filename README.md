# Personal Automation Workflows

## Focus
Building assistant-style workflows that connect information retrieval, routine processing, and day-to-day delivery for practical business use.

## Current direction
- AI agent prototypes and assistant-style chat workflows
- Workflow and research automation
- Local model integration and practical tools for real business tasks

## Stack / tools in use
- **Dify** — agent / assistant orchestration (self-hosted)
- **n8n** — workflow automation, HTTP and webhook integrations
- **Local LLM** — self-hosted models connected over an OpenAI-compatible API
- Automation scripts for routine setup, start/stop, and diagnostics

## Repository contents
- `n8n-dify-example.json` — an example n8n workflow that calls a Dify chat app over HTTP. Replace the placeholder API key in the Authorization header before running it.
- Notes on wiring workflow engines, local models, and recurring research / delivery tasks.

## How the pieces connect
- **n8n → Dify:** an HTTP Request node sends a chat message to the Dify chat-messages endpoint with a Bearer API key; `blocking` mode waits for the full reply.
- **Dify ↔ n8n:** n8n exposes a webhook; Dify calls it over the internal network. Private-network access must be allowed in the deployment proxy settings.
- **Local model:** the self-hosted model service is reached through an OpenAI-compatible endpoint; containerized services use the host alias instead of `localhost`.

## Background
I work in digital transformation and AI-enabled automation, linking information retrieval, routine processing, and daily delivery to real business needs.

## Status
Early stage: collecting public notes, reusable snippets, and workflow examples; actively iterating.
