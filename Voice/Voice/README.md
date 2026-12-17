# Voice — speech, conversation and text-to-speech

Turns what the person says into an understood request, and speaks the answer back,
in Kannada, English or Hindi.

| Path | What it does |
| --- | --- |
| `app/providers/speech_*.py` | Speech-to-text providers: Groq, OpenAI, Google, demo |
| `app/providers/tts_google.py` | Google text-to-speech |
| `app/providers/chat_groq.py` | Groq LLM for conversational detail extraction |
| `app/services/speech_service.py` | Picks a speech provider (`auto` → first configured, demo fallback) |
| `app/services/tts_service.py` | Picks TTS (Google or the browser's own voice) |
| `app/services/intent_service.py` | Detects language and intent (fill form, explain, repeat, stop…) |
| `app/services/conversation_service.py` | The voice → review → fill workflow |
| `app/services/request_details.py` | Pulls names, dates, numbers out of spoken sentences |
| `app/services/i18n.py` | All assistant wording in kn / en / hi |
| `app/api/v1/voice.py`, `tts.py` | `/v1/voice/*` and `/v1/tts/*` endpoints |
| `app/schemas/voice.py` | Voice/TTS request and response models |
| `tests/` | Intent, language, Groq, conversation and voice-flow tests |

This folder is part of the `app` Python package — run it from `Backend/` (see Backend/README.md).
Accuracy notes: [VOICE-ACCURACY.md](VOICE-ACCURACY.md)
