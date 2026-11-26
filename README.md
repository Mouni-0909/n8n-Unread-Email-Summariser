# AI-Powered Unread Email Summariser Using n8n

## Project Overview

The Unread Email Summariser is an AI-powered automation workflow developed using n8n, Gmail and OpenAI. It retrieves up to five unread emails, generates concise summaries and delivers them as a single consolidated email.

The application helps users save time by understanding important email content without opening each email individually.

## Project Objectives

- Automate unread email retrieval and summarisation.
- Generate concise and meaningful email summaries using AI.
- Deliver multiple summaries in a single email.
- Prevent repeated processing of previously summarised emails.
- Handle different email counts and exceptional scenarios.

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Gmail API | Email retrieval, delivery and status management |
| OpenAI GPT-4.1-mini | AI-powered email summarisation |
| JavaScript | Output validation and email ID processing |
| OAuth 2.0 | Gmail authentication |
| JSON | Workflow configuration and portability |

## Key Features

- Retrieves a maximum of five unread inbox emails per execution.
- Generates English summaries using the sender, subject and email preview.
- Restricts each summary to a maximum of 20 words.
- Combines individual summaries into a single plain-text email.
- Dynamically generates the email subject based on the number of emails processed.
- Automatically marks original emails as read after successful summary delivery.
- Excludes previously generated summary and notification emails.
- Sends a notification when no eligible unread emails are available.
- Avoids unnecessary OpenAI API calls when no emails require summarisation.

## Workflow Architecture

```mermaid
flowchart TD
    A[Manual Trigger] --> B[Gmail - Get Many Messages]
    B --> C{Check Unread Emails}
    C -->|True| D[Email Summarisation Agent]
    M[OpenAI GPT-4.1-mini] -.-> D
    D --> E[Validate Email Summaries]
    E --> F[Combine Email Summaries]
    F --> G[Send Email Summary]
    G --> H[Retrieve Original Email IDs]
    H --> I[Mark Original Emails as Read]
    C -->|False| J[Send No Unread Emails Notification]
```

## Workflow Components

| Node | Function |
|---|---|
| Manual Trigger | Initiates workflow execution |
| Get Many Messages | Retrieves up to five eligible unread emails |
| Check Unread Emails | Determines whether emails are available |
| Email Summarisation Agent | Generates individual email summaries |
| OpenAI Chat Model | Provides GPT-4.1-mini language model capabilities |
| Validate Email Summaries | Valid
