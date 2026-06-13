# Urgent URL Content Saver (n8n Workflow)

An automated backend workflow built on n8n that captures raw text messages from a Telegram bot, extracts and sanitizes web URLs, and archives the filtered clean text along with a standardized timestamp directly into a Notion workspace database block.

## 🌟 Key Features

- **Automated Telegram Trigger**: Instantly listens for incoming chat messages using a lightweight Telegram Webhook trigger node.
- **Deterministic URL Sanitization**: Integrated JavaScript parsing engine that extracts raw links and strips tracking parameters (e.g., `?utm_source`) to maintain strict database cleanliness.
- **Notion Block Insertion**: Appends the formatted clean URL alongside an accurate ISO standard timestamp directly inside the target Notion block component.
- **Fault-Tolerant Exception Handling**: Wrapped within structural `try/catch` logic blocks to ensure bad payloads or non-URL strings default safely without crashing the execution workflow.

## 🛠️ Architecture & Data Pipeline

The data flows through 3 main interconnected operational stages:
1. **Telegram Node**: Catches the incoming raw application JSON payload payload containing user text.
2. **Code Edit Node**: Evaluates text against a standard global Regex match pattern `/(https?:\/\/[^\s]+)/g`. Isolates the target link string, truncates query parameters using dynamic `.split('?')[0]` string slicing, and outputs a clean ISO time marker string.
3. **Notion Node**: Automatically maps variables into the predefined dynamic template syntax:
   ```text
   =Link: {{ $json.clean_url }}
   Date: {{ $json.timestamp }}
