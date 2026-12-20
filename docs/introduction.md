---
title: "Welcome to CallMissed API"
description: "CallMissed provides AI-powered communication APIs to deploy WhatsApp chatbots and voice call agents for your business."
slug: "introduction"
breadcrumb: "Getting Started"
---

# Welcome to CallMissed API

CallMissed provides AI-powered communication APIs to deploy WhatsApp chatbots and voice call agents for your business.

:::cards
/docs/quickstart | Quickstart | play | Make your first API call in under a minute
/docs/models | Models | boxes | 124 models — Indic STT/TTS, direct-routed LLMs, realtime voice, image gen, embeddings
/docs/managed-voice-agent | Managed Voice Agent | audio-lines | Speech-to-speech over one WebSocket — Deepgram-compatible or native
/docs/voice-agent | Voice Agent | phone | Real-time WebRTC agents with Indic speech pipeline
:::

## Overview

CallMissed is an AI Communication Infrastructure platform. Use our APIs to:

- Deploy **WhatsApp chatbots** with custom knowledge bases
- Build **AI voice call agents** for inbound calls
- Create **Smart IVR** flows with AI escalation
- Call **124 models** — LLM, STT, TTS, realtime voice, image and embeddings — from one endpoint, plus **more models we deploy on request**
- Use **OpenAI-compatible APIs** — same SDK, just change the base URL
- Manage **multi-tenant** deployments for your customers

## Base URL

All API requests go to:

```
https://api.callmissed.com
```

## Key Features

- **Indic Models** — STT, TTS, and LLM purpose-built for 22 Indic languages
- **Multi-tenant** — full data isolation between tenants
- **Real-time** — WebSocket voice streaming with ultra-low-latency STT→LLM→TTS pipeline
- **Webhooks** — WhatsApp Business API and Twilio integration
- **OpenAI-compatible** — use the OpenAI SDK with your `cm_` API key
- **Request Logging** — per-key request logs with latency, model, cost, and error tracking
