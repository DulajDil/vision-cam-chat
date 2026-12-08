# Vision Cam Chat

[![CI](https://github.com/DulajDil/vision-cam-chat/actions/workflows/ci.yml/badge.svg)](https://github.com/DulajDil/vision-cam-chat/actions/workflows/ci.yml)

Take a photo with your webcam and chat with an AI about it. The AI describes what it sees, and you can ask follow-up questions like "what colour is the mug?" or "what does the sign say?".

**Built with:** TypeScript · Node.js · Express · Amazon Bedrock (Claude) · OpenAI GPT-4o

---

## How it works

```mermaid
flowchart LR
    A[Webcam<br/>browser] -->|photo| B[Express API]
    B -->|image + question| C{AI provider}
    C --> D[Amazon Bedrock<br/>Claude]
    C --> E[OpenAI<br/>GPT-4o]
    D -->|answer| A
    E -->|answer| A
```

1. The browser captures a photo from your webcam.
2. The backend sends it to the AI provider you picked, Bedrock or OpenAI.
3. The AI describes the image, and you can keep asking questions about it.

Images are kept in memory only and replaced on every new photo. Your OpenAI key is sent with each request and never stored.

---

## Run it locally

You need Node.js 20+ and a webcam. For Bedrock you need an AWS profile with model access; for OpenAI, an API key.

```bash
git clone https://github.com/DulajDil/vision-cam-chat.git
cd vision-cam-chat

# backend
cd backend
cp env.example .env      # set AWS_PROFILE / BEDROCK_MODEL_ID if using Bedrock
npm install
npm run dev              # http://localhost:3000

# frontend (new terminal)
cd frontend
npm install
npm run build
python3 -m http.server 8000   # open http://localhost:8000
```

---

## API

| Method | Path | What it does |
| - | - | - |
| `GET` | `/health` | Backend is up |
| `POST` | `/analyze` | Send a photo (`frame`) and `provider`; get a description back |
| `POST` | `/ask` | Ask a question about the last photo |

For OpenAI, send your key in the `X-Api-Key` header.

---

## Project layout

```
backend/    Express API: routes, AI provider services, config
frontend/   TypeScript UI: camera, chat, provider picker
```

---

This is a demo project, not hardened for production (no auth or rate limiting). MIT licensed. See [LICENSE](LICENSE).
