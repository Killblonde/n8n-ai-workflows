# n8n AI Workflows

A collection of production-ready n8n workflows for AI-powered automation tasks.

## Workflows

### AI Chatbot with RAG
`workflows/ai-chatbot-rag/rag-agent-with-memory.json`

AI agent with Retrieval-Augmented Generation and conversation memory using Supabase vector store.

```mermaid
graph LR
    A[User Message] --> B[n8n Webhook]
    B --> C[Vector Search]
    C --> D[LLM with Context]
    D --> E[Response]
```

### Human-in-the-Loop Task Manager
`workflows/human-in-the-loop/task-manager-hitl.json`

AI-powered task assistant with calendar integration and human escalation for complex requests.

### Content Generation Pipeline
`workflows/content-generation/content-machine-v2.json`

Automated content creation: text generation, image creation, publishing to social media via Telegram.

### WhatsApp AI Chatbot
`workflows/whatsapp-ai-bot/whatsapp-ai-chatbot.json`

AI-powered WhatsApp bot with intent classification and automated responses.

### Multi-Agent System
`workflows/ai-agents/`

An army of specialized AI agents working together:
- **Orchestrator** — routes tasks to specialized agents
- **Email Agent** — handles email processing
- **Calendar Agent** — manages calendar events

## Tech Stack
- n8n (workflow automation)
- Claude API / OpenAI API
- Supabase (vector store + database)
- Telegram Bot API
- WhatsApp Business API

## How to Use

1. Import any `.json` file into your n8n instance
2. Configure credentials (API keys, webhook URLs)
3. Activate the workflow

## Setup
```bash
# Self-hosted n8n
docker run -it --rm \
  -p 5678:5678 \
  n8nio/n8n

# Then import workflows via n8n UI
```

## Author
**Roman Sukhov** — AI Engineer & Automation Specialist
- Telegram: [@sukhov_live](https://t.me/sukhov_live)
- YouTube: [@Sukhov_live](https://youtube.com/@Sukhov_live)
- Web: [24-ai.ru](https://24-ai.ru)
