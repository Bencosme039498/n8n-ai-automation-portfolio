
# Project 03 — AI Slack Assistant

![AI Slack Assistant](assets/cover.png)

## Overview

An intelligent conversational AI assistant integrated with Slack through n8n and powered by OpenAI GPT-5 mini.

The assistant enhances workplace communication and productivity by providing context-aware responses, maintaining conversational memory, and supporting multilingual interactions.

## Video Demonstration

[![Watch the demonstration](https://img.youtube.com/vi/nr_cJl5k_XY/hqdefault.jpg)](https://youtu.be/nr_cJl5k_XY)

[Watch on YouTube](https://youtu.be/nr_cJl5k_XY)

## Key Features

- Real-time Slack interaction through app mentions.
- AI-powered conversational responses.
- Context-aware conversational memory.
- User and channel-based session identification.
- Current date and time retrieval.
- Business productivity assistance.
- Multilingual support.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Slack API | Messaging integration |
| OpenAI GPT-5 mini | Large language model |
| Simple Memory | Conversational context |
| Date & Time Tool | Current date and time retrieval |

## Workflow Architecture

![Workflow Architecture](screenshots/workflow.png)

The workflow consists of six interconnected nodes:

1. Slack Trigger
2. AI Agent
3. OpenAI Chat Model
4. Simple Memory
5. Date & Time
6. Send a message

## How It Works

1. A user mentions the AI assistant in Slack.
2. The Slack Trigger receives the message.
3. The AI Agent processes the request using OpenAI.
4. Simple Memory maintains the conversational context.
5. The Date & Time tool is used when required.
6. The generated response is delivered to Slack.

## Workflow Execution

![Successful Workflow Execution](screenshots/workflow-execution.png)

## Installation and Setup

1. Import `P3 AI Slack workflow.json` into n8n.
2. Create and configure a Slack application.
3. Configure Slack and OpenAI credentials.
4. Replace the placeholder Slack channel ID.
5. Configure Slack Event Subscriptions and the signing secret.
6. Invite the Slack application to the selected channel.
7. Test the workflow by mentioning the assistant.

## Security and Limitations

- Credentials and environment-specific identifiers have been removed from the public workflow.
- Users must configure their own API credentials.
- Conversational memory uses a limited context window of 10 interactions.
- The assistant does not have access to external calendars, files, or databases.
- The workflow was demonstrated in manual test mode.

## Skills Demonstrated

- AI Agent Development
- Workflow Automation
- API Integration
- Prompt Engineering
- Conversational Memory Management
- Large Language Model Integration
- Business Process Automation

## Author

**Juan Alejandro Bencosme Diaz**

Bencosme AI Lab — AI Agents & Workflow Automation

- [GitHub](https://github.com/Bencosme039498)
- [YouTube](https://www.youtube.com/@BencosmeAILab)
