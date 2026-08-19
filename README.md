# ameba-examples

Runnable example apps for the **Amebaran MEC** platform, built on
`ameba-ai-sdk`. Each folder is a complete, standalone project you can clone,
configure with your own API key, and run against an Amebaran cluster.

```text
browser / phone  ──HTTP──▶  your app-server  ──ameba-sdk──▶  AI gateway ──▶ cluster AI
```

| Example | What it shows |
|---|---|
| [`hello-ameba/`](hello-ameba/) | The smallest useful app: one FastAPI file, one `/speech-translate` endpoint. Start here. |
| [`hello-world/`](hello-world/) | The realistic app-server shape: chat, ASR, TTS, embeddings, and a full RAG knowledge-base demo. |

More examples are being migrated here from the internal SDK repository.

## Before you start

1. **Get the SDK wheel.** `ameba-ai-sdk` is not on PyPI — download the wheel
   from your Amebaran doc-hub **Downloads** page and drop it into
   [`wheels/`](wheels/). (No cluster access? The code still reads fine as a
   reference for the app shape.)
2. **Get an API key.** Every key is a metered gateway customer — self-register
   one against your cluster's porin gateway:

   ```bash
   curl -X POST http://<gateway-host>/porin/v1/register \
        -H 'Content-Type: application/json' \
        -d '{"customer_id":"my-app","display_name":"My App"}'
   ```

   The key (`bsa_…`) comes back **once** — store it. Replace `<gateway-host>`
   with the address your operator gives you.
3. **Follow the guide.** Each example has a step-by-step walkthrough on the
   Amebaran doc-hub (Docs → Examples), including per-feature usage and key
   registration in detail.

## Layout of every example

- `README.md` — what it does and how to run it
- `.env.example` — copy to `.env`, fill in your gateway address + key
- `main.py` — the app; every AI call goes through one `AmebaAI` client
