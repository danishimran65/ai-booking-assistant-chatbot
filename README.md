# AI Booking Assistant – Chatbot Demo

> **Concept demo project.** The businesses shown are fictional. The bot in this demo is scripted, so it runs without an API key.

**Live demo:** https://ai-booking-assistant-demo-weld.vercel.app

A chatbot demo for three types of business (real estate, cafe and clinic) that answers FAQs, captures leads and books appointments, with a live leads dashboard.

## Features
- Switch between three business profiles
- FAQ answers and a step-by-step booking flow
- Every completed booking appears in a leads dashboard
- Reusable chat widget (`chatbot.js` / `chatbot.css`) that can be embedded on any website

## How a production version works
In client projects, the scripted replies are replaced with an LLM (OpenAI API) and the leads are sent to Google Sheets, a CRM or WhatsApp through **n8n** workflows.

## Tech
- HTML, CSS, JavaScript (no build step)

## Run locally
```bash
npx serve .
```

## Author
Built by **Danish Imran**, an AI chatbot and automation developer. Available for AI chatbots and agents on Fiverr.
