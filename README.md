# Autosend n8n Workflow Integration

A simple demonstration of connecting a custom web frontend to an automated email workflow using **n8n** and **Autosend**.

## Project Overview

This project captures user sign-up data from a web form and sends it to an n8n workflow via a webhook. The workflow then triggers an automated welcome email through the Autosend API.

### Workflow Diagram

```mermaid
graph LR
    A[Sign-up Form] -- "Webhook (POST)" --> B(n8n Workflow)
    B -- "HTTP Request" --> C[Autosend API]
    C -- "Email" --> D((User))
```

## How it Works

The integration follows a standard client-server pattern:
1.  **Frontend**: Captures name and email, then sends a JSON payload to the n8n webhook URL using the `fetch` API.
2.  **n8n**: Acts as the orchestrator, receiving the webhook and mapping the data into a personalized email request.
3.  **Autosend**: Delivers the email to the user.

*The full technical guide explaining the implementation details will be linked here soon.*
