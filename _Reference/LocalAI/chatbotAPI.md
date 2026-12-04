---
layout: default
title: Chatbot AI API
parent: Local AI Reference
nav_order: 1
has_toc: true
---
# Chatbot API

The Chatbot API provides programmatic access to your custom chatbots—supporting both **Standard** and **Agentic** engines, on-demand document knowledge retrieval, and persistent user memory. It uses an OpenAI-compatible request and response format.

**Endpoint:** `POST /api/v1/chatbots/:id/chat`

### Authentication

Use your **Project API Key** as a Bearer token in the Authorization header.

```bash
Authorization: Bearer df-abcdef1234567890...
```

### Request Parameters

| Name | Type | Description |
| :--- | :--- | :--- |
| `message` | String | **Required**. The user's input message. |
| `conversationId` | String | **Optional**. Omit on the first message (or pass `null`) to start a new conversation; the response returns a generated `conversationId` (and `"newConversation": true`). Send that exact `conversationId` back on subsequent turns with the same API key (and `user` value, if set) to preserve conversation history across requests. Custom IDs must match `^[a-zA-Z0-9_-]{1,64}$`. |
| `user` (or `userId`) | String | **Optional**. A unique identifier representing your end-user (1–64 characters `^[a-zA-Z0-9_.-]+$`). Omit or pass `null` when not needed. When provided in Agentic mode, enables persistent user memory and strictly isolates each end-user's facts and notes so one user cannot access another user's memory. |

### Chat and Memory Isolation

* **Chat Isolation:** Omit `conversationId` on the first turn so the server creates a unique session ID (returned in `conversationId` with `"newConversation": true`), or generate a unique UUID per user thread. Reuse that same `conversationId` with the same API key (and `user` value, if set) on every follow-up turn; conversation turns and transcripts are strictly scoped by chatbot, conversation ID, and caller identity.
* **Memory Isolation:** In Agentic mode, provide the `user` parameter when calling with a Project/User API Key or Dataset API Token. Data Foundry isolates each end-user's profile facts and note files in a separate per-user directory so User A cannot read, overwrite, or access User B's memories.

#### Identity & Memory Support

| Token / Identity | Conversation History | Persistent User Memory & Notes |
| :--- | :---: | :---: |
| **Project / User API Key** (with `user` parameter) | Yes | **Yes** (isolated per `user`) |
| **Project / User API Key** (no `user` parameter) | Yes | **Yes** (scoped to the key owner) |
| **Dataset API Token** (with `user` parameter) | Yes | **Yes** (isolated per `user`) |
| **Dataset API Token** (no `user` parameter) | Yes | **No** (no individual user identity) |
| **Study Participation Token** | Yes | **No** (not supported yet; passing `user` returns `403`) |

### Rate Limits

API requests are rate-limited per caller identity (and per `user` value when provided). Exceeding the burst limit returns HTTP `429 Too Many Requests` (`Rate limit exceeded`).

### Python Example:

You can interact with your custom chatbot and preserve conversation sessions using Python:

[Download Python Script]({% link assets/files/chatbot/chat.py %}){: .btn .btn-green download="chat.py"}

```python
import requests

api_key = "df-abcdef1234567890abcdef1234567890abcdef123456789="
chatbot_id = 42
url = f"{{ site.external_base_urls.datafoundryurl }}/api/v1/chatbots/{chatbot_id}/chat"

headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

conversation_id = None

def send_message(message: str) -> str:
    global conversation_id
    payload = {
        "message": message,
        "user": "student_jordan_101"
    }
    if conversation_id:  # omit on first turn; echo back on following turns
        payload["conversationId"] = conversation_id

    response = requests.post(url, headers=headers, json=payload)
    if response.status_code != 200:
        raise RuntimeError(f"Error {response.status_code}: {response.text}")

    result = response.json()
    conversation_id = result["conversationId"]
    return result["choices"][0]["message"]["content"]

print("Turn 1:\n", send_message("What is mentioned in the project documents about sustainability?"))
print("Turn 2:\n", send_message("Can you summarize those goals in two bullet points?"))
```

### Example Request (cURL)

```bash
# 1st message: omit conversationId
curl -X POST -H 'Content-Type: application/json' \
-H 'Authorization: Bearer YOUR_PROJECT_API_KEY' \
-d '{
  "message": "What is mentioned in the project documents about sustainability?",
  "user": "student_jordan_101"
}' \
 {{ site.external_base_urls.datafoundryurl }}/api/v1/chatbots/<CHATBOT_ID>/chat
# -> response returns "conversationId": "3f0c..." and "newConversation": true

# Follow-up messages: echo the returned conversationId with the same key and user
curl -X POST -H 'Content-Type: application/json' \
-H 'Authorization: Bearer YOUR_PROJECT_API_KEY' \
-d '{
  "message": "Can you summarize those goals in two bullet points?",
  "conversationId": "3f0c...",
  "user": "student_jordan_101"
}' \
 {{ site.external_base_urls.datafoundryurl }}/api/v1/chatbots/<CHATBOT_ID>/chat
```

### Example Response

```json
{
  "id": "chatcmpl-a1b2c3d4",
  "object": "chat.completion",
  "created": 1708012345,
  "model": "default",
  "conversationId": "3f0c...",
  "newConversation": true,
  "user": "student_jordan_101",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Based on the uploaded documents, the sustainability goals include..."
      },
      "finish_reason": "stop"
    }
  ]
}
```
