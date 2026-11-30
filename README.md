![GLM 5.3 Flash Abliterated API cover](cover.jpg)

# GLM 5.3 Flash Abliterated API on HEX

GLM 5.3 Flash Abliterated API on HEX. OpenAI-compatible text requests, token pricing, and an OpenCode quickstart for coding tasks.

[Get a HEX key](https://hexapi.io/app/chat) · [API docs](https://hexapi.io/docs) · [Model pricing](https://hexapi.io/pricing) · [Telegram bot](https://t.me/hexapi_app)

## Quickstart

Send the exact model ID `glm-5.3-flash-abliterated` to the OpenAI-compatible Chat Completions endpoint. Set `HEX_API_KEY` in your shell before running the example.

```bash
curl --fail-with-body https://api.hexapi.io/v1/chat/completions \
  -H "Authorization: Bearer $HEX_API_KEY" \
  -H 'Content-Type: application/json' \
  --data '{"model":"glm-5.3-flash-abliterated","messages":[{"role":"user","content":"Write a JavaScript function that groups an array of tasks by status. Include one small example."}],"max_tokens":512}'
```

## Working with GLM 5.3 Flash Abliterated

Use Flash for short coding and text tasks. Keep the requested output short during development and compare the result with GLM 5.3 on the same input before selecting a production default.

Use `"stream": true` for a server-sent event stream. Read chunks incrementally and retry with backoff if the service returns HTTP 429.

## OpenCode and model catalog

Refresh your HEX setup in the bot, then select **GLM 5.3 Flash Abliterated** in OpenCode. See the [HEX OpenCode setup](https://github.com/hexapi-io/hex-opencode-setup) and the [Abliterated and uncensored AI model catalog](https://github.com/hexapi-io/hex-model-catalog) for related models.

HEX provides hosted API access. Use the model under the [HEX Terms](https://hexapi.io/terms).
