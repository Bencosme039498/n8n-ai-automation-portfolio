
# AI Equity Portfolio Balancer

![Project Cover](assets/cover.png)

## Overview

An AI-powered financial automation system built with n8n that analyzes investment portfolios and generates intelligent rebalancing proposals based on user-defined equity and fixed income allocations.

## Video Demonstration

[![Watch the demonstration](https://img.youtube.com/vi/WmTYnQaPai8/maxresdefault.jpg)](https://youtu.be/WmTYnQaPai8)

## Key Features

- Natural language portfolio rebalancing requests.
- Automated market price retrieval.
- Equity and fixed income exposure analysis.
- Intelligent ETF portfolio rebalancing.
- Capital conservation validation.
- Automated Google Sheets updates.
- Mathematical calculations and financial verification.
- Professional HTML financial reports via Gmail.
- Telegram financial reports and execution notifications.
- Automated success and failure handling.

## Workflow Architecture

![Workflow Architecture](screenshots/workflow.png)

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| OpenAI GPT-5 Mini | AI reasoning and decision-making |
| Marketstack | Financial market data |
| Google Sheets | Portfolio data management |
| Calculator | Financial calculations |
| Gmail | HTML financial reporting |
| Telegram | Reports and notifications |

## Workflow Execution

1. Receive the user's target asset allocation.
2. Retrieve the current investment portfolio.
3. Obtain the latest available market closing prices.
4. Calculate current equity and fixed income exposures.
5. Generate proposed rebalancing quantities.
6. Validate capital conservation and target allocation.
7. Update and verify Google Sheets.
8. Deliver financial reports through Gmail and Telegram.
9. Send the final execution status.

## Financial Validation

- Maximum capital difference: USD 0.20.
- Maximum allocation deviation: 0.10 percentage points.
- Non-negative asset quantities.
- Fractional shares supported.
- Spreadsheet verification after updates.
- Maximum of two correction attempts.

## Successful Execution

![Successful Execution](screenshots/workflow-execution.png)

## Workflow File

[Download the n8n workflow](P4%20AI-equity-portfolio-balancer.json)

## Setup Instructions

1. Import the JSON workflow into n8n.
2. Configure OpenAI credentials.
3. Configure Marketstack credentials.
4. Connect Google Sheets.
5. Configure Gmail and Telegram credentials.
6. Replace placeholder spreadsheet IDs, email addresses and Telegram chat IDs.
7. Test the workflow before activation.

## Disclaimer

This project is intended for educational and demonstration purposes. It generates proposed portfolio adjustments but does not execute actual financial trades. All investment decisions require human review.

## Author

**Juan Alejandro Bencosme Diaz**

Bencosme AI Lab — Project 04

