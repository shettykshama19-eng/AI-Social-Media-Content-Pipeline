# AI Social Media Content Pipeline

## Project Overview
An AI-powered social media content generation and approval workflow built using n8n.

Users send a content idea, target audience, and brand tone through Telegram. Groq AI generates platform-specific content for Instagram, LinkedIn, and Twitter/X.

Users can approve or reject the generated content through Telegram. Google Sheets tracks the content and its approval status.

## Technologies Used
- n8n
- Telegram Bot API
- Groq AI
- Google Sheets

## Key Features
- Automated content generation
- Platform-specific content formatting
- Telegram-based approval and rejection
- Google Sheets integration

## Workflow
1. Receive content ideas through Telegram.
2. Generate social media drafts using AI.
3. Send drafts for review.
4. Approve or reject drafts.
5. Update the Google Sheets publishing calendar.

## Setup
Import the JSON workflow into n8n and configure your own Telegram, Groq, and Google Sheets credentials.

**Note:** Configure your own credentials before running the workflow.
