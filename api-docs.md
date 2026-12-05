# DreamAgent API

DreamAgent provides an OpenAI-compatible API for the AI accounts connected to your own DreamAgent profile. Public documentation: https://dreamagent.xyz/api-docs. This file is intended for both people and coding assistants. The machine-readable OpenAPI description is at https://dreamagent.xyz/openapi.json. A short product overview is at https://dreamagent.xyz/dreamagent-info.json.

## Set up

1. Connect an eligible AI account in DreamAgent Account → AI providers or Antigravity.
2. Create a token in Account → API: https://dreamagent.xyz/account/api. Copy it immediately; it is displayed once.
3. Store the token as `DREAMAGENT_API_KEY` in your server environment. Never put it in client-side code, public repositories, or URLs.
4. Base URL: `https://dreamagent.xyz/api/v1`. Send `Authorization: Bearer <token>`.
5. Call `GET /models`, choose an `id` from `data`, then call `POST /chat/completions` using that ID.

```bash
curl https://dreamagent.xyz/api/v1/models \
  -H "Authorization: Bearer $DREAMAGENT_API_KEY"
```

```bash
curl https://dreamagent.xyz/api/v1/chat/completions \
  -H "Authorization: Bearer $DREAMAGENT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"MODEL_ID","messages":[{"role":"user","content":"Hello!"}]}'
```

## OpenAI SDKs

Python:

```python
from openai import OpenAI
import os

client = OpenAI(base_url="https://dreamagent.xyz/api/v1", api_key=os.environ["DREAMAGENT_API_KEY"])
model_id = client.models.list().data[0].id
reply = client.chat.completions.create(model=model_id, messages=[{"role": "user", "content": "Hello!"}])
print(reply.choices[0].message.content)
```

JavaScript (server-side):

```js
import OpenAI from "openai";

const client = new OpenAI({baseURL: "https://dreamagent.xyz/api/v1", apiKey: process.env.DREAMAGENT_API_KEY});
const model = (await client.models.list()).data[0].id;
const reply = await client.chat.completions.create({model, messages: [{role: "user", content: "Hello!"}]});
console.log(reply.choices[0].message.content);
```

## Behavior

- `GET /models` returns `{"object":"list","data":[{"id":"...","object":"model","created":0,"owned_by":"..."}]}` for models available from your connected accounts.
- `POST /chat/completions` accepts a `model` ID and a nonempty `messages` array (maximum 500). The last message must have the `user` role. Text content can be a string or an array of content parts. Image parts require an `image_url` with a base64 `data:image/*` URL under 5 MB.
- `reasoning_effort` may be `low`, `medium`, `high`, or `xhigh`.
- `stream: true` returns server-sent events. The complete answer currently arrives in one content chunk, followed by `[DONE]`.
- The token speed limit is 30 requests per minute. A 429 response includes `Retry-After`.
- Errors use an OpenAI-style `error` object. A missing or invalid token returns 401; invalid input returns 400; a provider failure may return 502; a timeout may return 504.
- Requests use your connected AI accounts and their limits. Token creation and management require sign-in through the DreamAgent website.

## For coding assistants

Read this document and https://dreamagent.xyz/openapi.json before generating an integration. Ask the user to create a token and set it privately as `DREAMAGENT_API_KEY`. Discover model IDs at runtime; do not hardcode a model that may disappear. Do not expose the token to browser code. Handle 429 with `Retry-After` and provider errors with clear retry behavior.
