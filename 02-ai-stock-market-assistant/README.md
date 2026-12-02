# Project 02 — AI Stock Market Assistant

![Project Cover](assets/cover.png)

## Overview

An AI-powered stock market assistant built with n8n, OpenAI, Marketstack API, and Google Sheets to automate stock price retrieval, portfolio updates, and conversational financial analysis.

## Video Demonstration

[![Watch the demonstration](https://img.youtube.com/vi/iHkIn5Ty81A/hqdefault.jpg)](https://youtu.be/iHkIn5Ty81A)

[Watch the full demonstration on YouTube](https://youtu.be/iHkIn5Ty81A)

## Key Features

- Automated stock market data retrieval.
- End-of-day closing price updates.
- Google Sheets integration.
- Portfolio market value calculation.
- Identification of the largest portfolio positions.
- Portfolio weight analysis.
- Conversational memory.
- AI agent orchestration and dynamic tool calling.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and AI orchestration |
| OpenAI GPT-4.1-mini | Natural language processing and reasoning |
| Marketstack API | Stock market data retrieval |
| Google Sheets | Portfolio data management |
| Simple Memory | Conversational context |

## Workflow Architecture

![Workflow Architecture](screenshots/workflow.png)

The workflow consists of seven interconnected nodes:

1. Chat Trigger
2. AI Agent
3. OpenAI Chat Model
4. Simple Memory
5. Google Sheets — Get Rows
6. Marketstack — Get End-of-Day Data
7. Google Sheets — Update Row

## Workflow Execution

![Workflow Execution](screenshots/workflow-execution.png)

The AI agent retrieves stock tickers from Google Sheets, queries Marketstack for the latest available closing prices, and updates the corresponding spreadsheet records.

Users can also request portfolio valuations and financial summaries through natural language.

## Installation and Configuration

1. Download the workflow JSON file from this repository.
2. Import the workflow into n8n.
3. Configure your OpenAI credentials.
4. Configure your Marketstack API credentials.
5. Connect your Google Sheets account.
6. Select your spreadsheet in both Google Sheets nodes.
7. Prepare a spreadsheet with the following columns: Ticker, Quantity, Price, and Total. Verify the column mappings before execution.
8. Open the chat and start interacting with the AI agent.

## Security

The exported workflow has been sanitized to remove private credential references, spreadsheet identifiers, and instance-specific metadata.

Users must configure their own credentials before executing the workflow.

## Disclaimer

This project is intended for educational and technical demonstration purposes only. Market data is based on available end-of-day prices and does not represent real-time stock quotes.

This project does not constitute financial or investment advice.

## Author

**Juan Alejandro Bencosme Diaz**

Bencosme AI Lab

Artificial Intelligence | Automation | Software Development

- [GitHub](https://github.com/Bencosme039498)
- [YouTube](https://www.youtube.com/@BencosmeAILab)