# WhatsApp AI Agent — n8n Workflow

An intelligent WhatsApp assistant built with **n8n**, powered by **OpenAI GPT-4o**, with **Pinecone RAG**, **Google Calendar** integration, and **automated daily reporting**.

## Features

- **AI-Powered Chat**: Responds to WhatsApp messages using GPT-4o-mini with conversation memory
- **RAG Knowledge Base**: Retrieves relevant info from Pinecone vector store for personalized answers
- **Calendar Awareness**: Checks Google Calendar for availability when asked about schedule
- **Conversation Logging**: Logs all interactions to Google Sheets
- **Daily Summary Report**: Scheduled LLM-generated analysis of daily conversations sent via WhatsApp

## Architecture

```
WhatsApp Webhook → Extract Fields → AI Agent (GPT-4o-mini)
                                        ├── Pinecone Vector Store (RAG)
                                        ├── Google Calendar Tool
                                        └── Buffer Memory (per sender)
                                    → Log to Google Sheets
                                    → Send WhatsApp Reply

Schedule Trigger (daily) → Read Logs → Filter Today → LLM Analysis → Send Summary
```

## Setup

### Prerequisites
- n8n instance (self-hosted or cloud)
- OpenAI API key
- WhatsApp Business API access
- Google Calendar & Sheets OAuth credentials
- Pinecone API key + index

### Installation

1. Import `whatsapp-agent-n8n.json` into your n8n instance
2. Replace all placeholder credentials:
   - `YOUR_OPENAI_CREDENTIAL_ID`
   - `YOUR_WHATSAPP_CREDENTIAL_ID`
   - `YOUR_GOOGLE_CALENDAR_CREDENTIAL_ID`
   - `YOUR_GOOGLE_SHEETS_CREDENTIAL_ID`
   - `YOUR_PINECONE_CREDENTIAL_ID`
3. Update placeholder values:
   - `YOUR_EMAIL@gmail.com` → your Google Calendar email
   - `YOUR_WHATSAPP_PHONE_NUMBER_ID` → your WhatsApp Business phone number ID
   - `RECIPIENT_PHONE_NUMBER` → target phone number
   - `YOUR_GOOGLE_SHEET_ID` → your Google Sheets document ID
4. Configure your WhatsApp webhook URL
5. Activate the workflow

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Orchestration | n8n |
| LLM | OpenAI GPT-4o / GPT-4o-mini |
| Vector DB | Pinecone |
| Embeddings | OpenAI Embeddings |
| Messaging | WhatsApp Business API |
| Calendar | Google Calendar API |
| Logging | Google Sheets |

## License

MIT
