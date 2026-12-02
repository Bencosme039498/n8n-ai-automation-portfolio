
# Project 01 — Telegram AI Assistant
![Project Cover](assets/cover.png)
![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--5_mini-412991)
![Telegram](https://img.shields.io/badge/Telegram-Bot_API-26A5E4)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Project Overview

An AI-powered conversational assistant built with n8n, OpenAI, and Telegram, featuring conversational memory, dynamic tool calling, and event-driven automation.

The project demonstrates how large language models can be integrated with messaging platforms and external tools to build intelligent conversational systems.

## Video Demonstration

[![Telegram AI Assistant Demo](https://img.youtube.com/vi/WxQPUe3yu2w/hqdefault.jpg)](https://youtu.be/WxQPUe3yu2w)

**[Watch the full demonstration on YouTube](https://youtu.be/WxQPUe3yu2w)**

The demonstration includes workflow architecture, conversational memory, tool calling, production deployment, and execution monitoring.

## Key Features

- AI-powered conversational responses.
- Context-aware conversational memory.
- Session management using Telegram Chat ID.
- Dynamic tool calling.
- Real-time date and time retrieval.
- Telegram Bot API integration.
- Event-driven workflow automation.
- Production deployment in n8n.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| OpenAI GPT-5 mini | Large language model |
| Telegram Bot API | Messaging interface |
| Simple Memory | Conversational context |
| Date & Time | External tool integration |
| JSON | Workflow configuration |

## Workflow Architecture

![Workflow Architecture](screenshots/workflow.png)

The workflow consists of six interconnected nodes:

1. **Telegram Trigger:** Receives incoming user messages.
2. **AI Agent:** Processes requests and orchestrates tools.
3. **OpenAI Chat Model:** Generates conversational responses.
4. **Simple Memory:** Maintains conversation context using Telegram Chat ID.
5. **Date & Time:** Retrieves current date and time information.
6. **Telegram Send Message:** Delivers the generated response.

## Successful Workflow Execution

![Successful Execution](screenshots/workflow-execution.png)

The workflow was successfully tested through Telegram interactions, demonstrating conversational memory, tool calling, and automated message delivery.

## Example Interactions

### Conversational Memory

> Hi! I'm Juan Alejandro Bencosme Diaz.
> Remember my name and tell me the current date and time.

### Context Retrieval

> What's my full name and the current time?

### Temporal Reasoning

> How many days until Christmas?

## Installation and Configuration

### Prerequisites

- An n8n instance.
- An OpenAI API key.
- A Telegram bot created through BotFather.

### Setup Instructions

1. Download the [workflow JSON file](P1%20AI%20Telegram%20workflow.json).
2. Import the workflow into n8n.
3. Configure your Telegram credentials.
4. Configure your OpenAI credentials.
5. Verify the AI model and memory settings.
6. Test the workflow through Telegram.
7. Publish the workflow to enable automatic execution.

## Security and Limitations

- Users must configure their own API credentials.
- Sensitive credentials are not intended to be included in the public repository.
- Conversational memory is session-based and is not designed for permanent storage.
- The current implementation is intended for private Telegram conversations.

## Skills Demonstrated

- AI Agent Development
- LLM Integration
- Workflow Automation
- API Integration
- Conversational Memory
- Tool Calling
- Event-Driven Architecture
- Production Deployment
- Execution Monitoring

## Project Status

- Development: Completed
- Functional Testing: Completed
- Production Deployment: Completed
- Video Demonstration: Published

## Author

**Juan Alejandro Bencosme Diaz**

AI Engineering | Intelligent Automation | Software Development

- [GitHub](https://github.com/Bencosme039498)
- [YouTube — Bencosme AI Lab](https://www.youtube.com/@BencosmeAILab)

---

*Bencosme AI Lab — Turning ideas into intelligent solutions.*
