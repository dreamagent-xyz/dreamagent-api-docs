# DreamAgent API

Use your own DreamAgent API token to call models available through AI accounts connected to your DreamAgent profile. The API accepts OpenAI-compatible chat completion requests.

## Start

1. Sign in at [DreamAgent](https://dreamagent.xyz/).
2. Create a personal token in [API settings](https://dreamagent.xyz/account/api).
3. Fetch current model IDs from `GET https://dreamagent.xyz/api/v1/models`.
4. Send chat requests to `POST https://dreamagent.xyz/api/v1/chat/completions`.

```bash
curl https://dreamagent.xyz/api/v1/models \
  -H "Authorization: Bearer YOUR_DREAMAGENT_API_TOKEN"
```

```bash
curl https://dreamagent.xyz/api/v1/chat/completions \
  -H "Authorization: Bearer YOUR_DREAMAGENT_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"model":"MODEL_ID_FROM_MODELS_ENDPOINT","messages":[{"role":"user","content":"Hello"}]}'
```

Store tokens only in trusted server-side configuration. Available models can change, so discover them at runtime.

## For coding assistants

Read the [plain-text API guide](https://dreamagent.xyz/api-docs.md), [OpenAPI schema](https://dreamagent.xyz/openapi.json), and [DreamAgent overview](https://dreamagent.xyz/dreamagent-info.json) before implementing a client. The [interactive API guide](https://dreamagent.xyz/api-docs) is for people.

## What is DreamAgent?

DreamAgent turns natural-language requests into working software and creative outputs. Agents plan, build, review, and revise websites, applications, dashboards, games, documents, images, and automations. Users can inspect previews and source files, request changes, and use their connected AI accounts through a personal API token. The overview JSON above is the canonical concise description for automated tools.

This repository contains public documentation only. It does not contain the platform source code, private keys, or user data.
