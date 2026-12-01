# Line Chatbot with LangChain & Ollama

> A LINE chatbot in Python for a university department that answers two fixed Thai keywords with set replies and answers other questions from a text file with LangChain, Chroma, and a local Ollama model.

## Overview

A LINE chatbot in Python that answers two fixed Thai keywords with set replies and answers other questions from a text file with LangChain, Chroma, and a local Ollama model.

## Objectives

This is a university project titled "Development of EEBot for Public Relations of the Department of Electrical Engineering". The bot answers questions about the department in LINE. It gives fixed answers for common requests and uses retrieval from a text file for other questions.

## Key Features

- Runs a Flask app. LINE sends webhook events to the `/` route. The app passes each event to the LINE SDK `WebhookHandler`, which checks the `X-Line-Signature` header.
- At startup, it loads `text02new.txt` (UTF-8), splits it into chunks of 3,000 characters with no overlap, and stores the chunks in an in-memory Chroma vector store with GPT4All embeddings.
- Handles text messages:
  - `ประวัติ` ("history"): replies with a fixed Thai paragraph about the history of the Department of Electrical Engineering.
  - `สถานที่ตั้ง` ("location"): replies with a LINE location message that has a title, an address, and map coordinates.
  - Any other text: runs a LangChain `RetrievalQA` chain. The chain finds matching chunks in the vector store and asks the Ollama model `llama3.2:3b` to answer. The prompt asks for at most three sentences, in Thai only, and asks the model to say it does not know when the context has no answer.
- Serves files from a `static/` folder at `/static/<path>`. The repo does not include this folder.

## Architecture

All code is in one file, `chatbot.py`.

```text
LINE platform
  -> HTTPS tunnel (for example ngrok)
  -> Flask app, route "/" (Werkzeug ProxyFix)
  -> LINE SDK WebhookHandler (checks X-Line-Signature)
  -> handle_text_message
       fixed keyword  -> fixed reply (LineBotApi)
       other text     -> RetrievalQA: Chroma (in memory, GPT4All embeddings)
                         + Ollama llama3.2:3b -> reply (LineBotApi)
```

## System Workflow

1. At startup, the app loads `text02new.txt`, splits it into chunks, and builds the in-memory Chroma vector store.
2. A user sends a text message in LINE. LINE posts the webhook event to `/`.
3. `WebhookHandler` checks the signature and calls the text message handler.
4. If the text is `ประวัติ` ("history") or `สถานที่ตั้ง` ("location"), the bot sends the fixed reply.
5. For other text, the bot runs the retrieval chain and replies with the model's answer.

## Tech Stack

- Python
- Flask, with Werkzeug `ProxyFix` for running behind a proxy
- LINE Messaging API SDK for Python (`line-bot-sdk`), with the older `linebot` module (`LineBotApi`, `WebhookHandler`)
- LangChain (`langchain`, `langchain-community`, `langchain-ollama`) with `RetrievalQA`
- Chroma vector store
- GPT4All embeddings (`GPT4AllEmbeddings`)
- Ollama with the `llama3.2:3b` model
- ngrok, or any HTTPS server, to expose the webhook

## Quick Start

1. Install [Ollama](https://ollama.ai/download) and download the model:

   ```bash
   ollama pull llama3.2:3b
   ```

2. Install the Python packages. `gpt4all` is not in the original list, but `GPT4AllEmbeddings` needs it.

   ```bash
   pip install flask line-bot-sdk werkzeug langchain langchain-community langchain-ollama chromadb gpt4all
   ```

3. Put your knowledge file, `text02new.txt`, in the folder where you start the app. The repo does not include it.

4. Add your LINE channel secret and channel access token. The code does not read environment variables. Replace the placeholder values of `channel_secret` and `channel_access_token` near the top of `chatbot.py`. Do not commit real values.

5. Fix the module name check. As committed, `chatbot.py` uses `_name_` and `_main_` where Python expects `__name__` and `__main__`. Python stops with a `NameError` at `Flask(_name_)` until you change both lines.

6. Start the app. Flask listens on port 5000 by default.

   ```bash
   python chatbot.py
   ```

7. Expose the app over HTTPS, for example with ngrok:

   ```bash
   ngrok http 5000
   ```

8. In the LINE Developers Console, set the **Webhook URL** to the HTTPS URL from ngrok.

## Configuration

The code has no configuration file and reads no environment variables. These values are set in `chatbot.py`:

| Value | Setting in code |
| --- | --- |
| LINE credentials | `channel_secret`, `channel_access_token` (placeholders) |
| Knowledge file | `text02new.txt` |
| Chunk size and overlap | 3,000 characters, no overlap |
| Model | `llama3.2:3b` |
| Port | Flask default, 5000 |

## Usage

| User sends | Bot replies |
| --- | --- |
| `ประวัติ` ("history") | A fixed Thai paragraph. It says the department was founded in 2550 BE (2007) and lists its research areas. |
| `สถานที่ตั้ง` ("location") | A location message with the title `ภาควิชาวิศวกรรมไฟฟ้า` ("Department of Electrical Engineering"). |
| `ภาควิชานี้ก่อตั้งปีไหน` ("What year was this department founded?") | An answer from `llama3.2:3b` based on `text02new.txt`, for example `ภาควิชาวิศวกรรมไฟฟ้า ก่อตั้งตั้งแต่ปี พ.ศ. 2550` ("The Department of Electrical Engineering was founded in 2550 BE (2007)."). |

The third answer is illustrative. The real answer depends on your `text02new.txt` and on the model.

## Project Structure

- `chatbot.py`: the Flask app, the LINE handlers, and the retrieval chain.
- `docs/banner.png`: the banner image (not shown in this README).

## Testing & Evaluation

This repo has no automated tests and no CI configuration.

## Deployment

There is no deployment setup. The app runs locally with `python chatbot.py`, and ngrok or another HTTPS server exposes the webhook to LINE.

## Monitoring & Observability

The app has no logging setup and no health endpoint. It prints the text of each incoming message to stdout, and the model streams its answer to stdout. A GET request to `/` returns `Hello Line Chatbot`. The app hides Python warnings, and it hides console output while it builds the vector store.

## Security

- `WebhookHandler` checks the `X-Line-Signature` header of each webhook request.
- The LINE credentials are hard-coded placeholders in `chatbot.py`. The code has no `.env` or environment variable support. Do not commit real values.
- The webhook route catches every exception with a bare `except` and always returns `Hello Line Chatbot`. Invalid signatures and handler errors do not show up as errors.
- The app prints every incoming message to stdout. Treat the console output as user data.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `NameError` at `Flask(_name_)` | Change `_name_` and `_main_` to `__name__` and `__main__` (see [Quick Start](#quick-start), step 5). |
| The app fails at startup because it cannot find `text02new.txt` | Put `text02new.txt` in the folder where you start the app. |
| An import error for `gpt4all` | Install it with `pip install gpt4all`. |
| The bot does not reply to other questions | Check that Ollama is running and that `llama3.2:3b` is pulled. |
| The bot does not reply at all | Check the webhook URL in the LINE Developers Console and the channel credentials in `chatbot.py`. The route hides errors, so watch the console output. |

## Known Limitations

- As committed, the script does not start, because of the `_name_` and `_main_` typos (see [Quick Start](#quick-start), step 5).
- The LINE credentials are hard-coded placeholders. The code has no `.env` or environment variable support.
- `text02new.txt` is not in the repo. Without it, the app fails at startup.
- The vector store lives in memory. The app rebuilds it at every start.
- For `ประวัติ` ("history"), the code sends the fixed reply and then also runs the retrieval chain. The second `if` has the `else`, so the first keyword falls through to it. The second reply reuses the same reply token, which LINE accepts only once, so that reply fails.
- The webhook route catches every exception with a bare `except` and always returns `Hello Line Chatbot`. Invalid signatures and handler errors do not show up as errors.
- The bot handles text messages only.
- The code builds a new model client and chain for every message.
- The repo has no requirements file, so package versions are not pinned.

## Contributing

This is a personal project. Open an issue to report a bug or suggest a change.

## Documentation

Portfolio: https://suphanut.pages.dev

## License & Ownership

This repository has no licence file, so default copyright applies.

Maintained by fluke-suphanut.
