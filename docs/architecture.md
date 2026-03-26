# Architecture

## Overview

This repository contains a collection of n8n workflows designed for AI-powered automation. Each workflow is a standalone JSON file that can be imported directly into any n8n instance.

## Workflow Categories

### 1. RAG-based Chatbot (`ai-chatbot-rag/`)

**Pattern:** Telegram Trigger -> Switch (voice/text) -> Transcribe -> AI Agent -> Response

- Handles both voice and text messages via Telegram
- Uses OpenAI Whisper for speech-to-text
- Retrieves context from Supabase vector store (RAG)
- Maintains conversation memory via PostgreSQL
- Logs all messages to Supabase for analytics

**Key components:**
- Vector Store Tool (Supabase + OpenAI Embeddings)
- PostgreSQL Chat Memory
- OpenAI GPT-4o as the main LLM

### 2. Human-in-the-Loop Task Manager (`human-in-the-loop/`)

**Pattern:** Telegram Webhook -> AI Agent with Calendar Tools -> Conflict Detection -> Human Approval -> Response

- Calendar management via Google Calendar API
- Detects scheduling conflicts and presents options to the user
- Supports voice input with automatic transcription
- Daily schedule notifications via cron trigger

### 3. Content Generation Pipeline (`content-generation/`)

**Pattern:** Telegram Webhook -> Video Processing -> AI Content Generation -> Publishing

- Receives video content via Telegram
- Processes files with size validation (under 20MB for Telegram API)
- Generates content using AI models
- Publishes to social media channels

### 4. WhatsApp AI Bot (`whatsapp-ai-bot/`)

**Pattern:** WhatsApp Webhook -> Filter Inbound -> AI Agent -> Send Response

- Integrates with WhatsApp Business API via Radist.online
- Filters inbound messages only
- AI-powered response generation with conversation memory
- Webhook management for test and production environments

### 5. Multi-Agent System (`ai-agents/`)

**Pattern:** Telegram Trigger -> Orchestrator Agent -> Specialized Sub-Agents -> Response

The orchestrator routes tasks to specialized agents:

- **Email Agent** — send, reply, draft, label, and retrieve emails via Gmail
- **Calendar Agent** — create, update, delete, and query Google Calendar events
- **Contact Agent** — manage contacts for cross-agent coordination
- **Web Search** — real-time web search via Tavily API

## Common Patterns

### Input Handling
All workflows support both text and voice input:
1. Switch node detects input type (voice vs text)
2. Voice messages are transcribed using OpenAI Whisper
3. Unified text is passed to the AI agent

### Memory Management
- **Short-term:** Window Buffer Memory (last N messages)
- **Long-term:** PostgreSQL-based chat memory with session keys
- **Knowledge base:** Supabase vector store with OpenAI embeddings

### Error Handling
- Sub-agent workflows use `onError: continueErrorOutput` for graceful degradation
- Fallback "Try Again" responses when agent execution fails

## Deployment

All workflows are designed for self-hosted n8n instances. Required external services:
- OpenAI API (or OpenRouter for model routing)
- Supabase (PostgreSQL + Vector Store)
- Telegram Bot API
- Google Workspace APIs (Gmail, Calendar)
- WhatsApp Business API (via Radist.online)
