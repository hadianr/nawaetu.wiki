# Tanya Nawaetu (AI Assistant)

*Tanya Nawaetu* ("Ask Nawaetu") at [/mentor-ai](https://nawaetu.com/mentor-ai) is an Islamic assistant.

## How it answers
- Designed to ground answers in the Quran, Sunnah and hadith **with references**.
- Says so when a source **cannot be confirmed**, instead of inventing one.
- **Does not replace a qualified scholar.**
- **Civic questions without taking sides**: political questions are answered with Islamic principles (trust, justice, consultation, checking news) and the main scholarly views. It never endorses or rejects a party, candidate, figure, law or protest.
- **Speaks everyday Indonesian**, including terms such as *privilege*, *ordal*, *cawe-cawe*, *buzzer*, *pencitraan* and *serangan fajar*.

## Limits
- 10 messages per day per account, held on the server, plus a per-minute limit to protect the service.
- Chat history can be saved and deleted (`/api/mentor-ai/history`).

## Under the hood
A model router tries providers in order: **Google Gemini** (primary), **Groq** (fast fallback), then **OpenRouter** (final fallback). The system instruction lives in `src/lib/llm-providers/system-instruction.ts`. See [[Architecture]].
