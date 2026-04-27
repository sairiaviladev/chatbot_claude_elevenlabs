# 🎙 voice-chatbot

> Voice chatbot that combines **Claude AI** as the brain and **ElevenLabs** for text-to-speech synthesis. Single HTML file, no build step, no dependencies.

![Claude](https://img.shields.io/badge/Claude-claude--sonnet--4-black?style=flat-square)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-eleven__multilingual__v2-yellow?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

---

## Features

- Conversational memory across the session
- Auto-plays AI responses via ElevenLabs voices
- Configurable assistant personality via system prompt
- 7 ElevenLabs voices to choose from
- Supports Spanish and English out of the box
- Dark UI, zero dependencies — just one HTML file

## Demo

Open `voice-chatbot.html` directly in your browser. No server needed.

## Setup

### 1. Get your API keys

| Service | Where to get it |
|---|---|
| Anthropic (Claude) | [console.anthropic.com](https://console.anthropic.com) |
| ElevenLabs | [elevenlabs.io → Profile → API Key](https://elevenlabs.io) |

### 2. Open the file

```bash
open voice-chatbot.html
# or just double-click it
```

### 3. Paste your keys

Click the **Configuración** panel at the top of the app and enter both API keys.

> **Note:** ElevenLabs' free plan includes ~10,000 characters/month — enough to get started.

## Usage

1. Type a message in the input field and press **Enter** or click the send button
2. Claude responds and ElevenLabs automatically reads the reply aloud
3. You can replay any previous message with the **Escuchar** button
4. Customize the assistant's personality by editing the system prompt in settings

## Configuration

| Setting | Description | Default |
|---|---|---|
| ElevenLabs API Key | Your ElevenLabs key | — |
| Voice | One of 7 available ElevenLabs voices | Rachel |
| System prompt | Personality / instructions for Claude | Friendly assistant in Spanish |

## Tech stack

- [Claude API](https://docs.anthropic.com) — `claude-sonnet-4-20250514`
- [ElevenLabs API](https://elevenlabs.io/docs) — `eleven_multilingual_v2`
- Vanilla HTML/CSS/JS — no framework, no bundler

## Security

This app calls both APIs directly from the browser. **Do not deploy it publicly** with your API keys hardcoded — they would be exposed to anyone who opens the page.

For a production setup, proxy API calls through a backend server that keeps the keys server-side.

## License

MIT
