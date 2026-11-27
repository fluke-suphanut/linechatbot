# Line Chatbot with LangChain & Ollama

![Banner: a yellow speech bubble and a red map pin above an open book](docs/banner.png)

A LINE chatbot in Python that answers two fixed Thai keywords with set replies and answers other questions from a text file with LangChain, Chroma, and a local Ollama model.

Portfolio: https://suphanut.pages.dev

## What it does

- Runs a Flask app. LINE sends webhook events to the `/` route. The app passes each event to the LINE SDK `WebhookHandler`, which checks the `X-Line-Signature` header.
- At startup, it loads `text02new.txt` (UTF-8), splits it into chunks of 3,000 characters with no overlap, and stores the chunks in an in-memory Chroma vector store with GPT4All embeddings.
- Handles text messages:
  - `ประวัติ` ("history"): replies with a fixed Thai paragraph about the history of the Department of Electrical Engineering.
  - `สถานที่ตั้ง` ("location"): replies with a LINE location message that has a title, an address, and map coordinates.
  - Any other text: runs a LangChain `RetrievalQA` chain. The chain finds matching chunks in the vector store and asks the Ollama model `llama3.2:3b` to answer. The prompt asks for at most three sentences, in Thai only, and asks the model to say it does not know when the context has no answer.
- Serves files from a `static/` folder at `/static/<path>`. The repo does not include this folder.

## Why

The slide deck in this repo (`project line chat bot.pdf`) presents it as a university project titled "Development of EEBot for Public Relations of the Department of Electrical Engineering". The bot answers questions about the department in LINE. It gives fixed answers for common requests and uses retrieval from a text file for other questions.

## Tech stack

- Python
- Flask, with Werkzeug `ProxyFix` for running behind a proxy
- LINE Messaging API SDK for Python (`line-bot-sdk`), with the older `linebot` module (`LineBotApi`, `WebhookHandler`)
- LangChain (`langchain`, `langchain-community`, `langchain-ollama`) with `RetrievalQA`
- Chroma vector store
- GPT4All embeddings (`GPT4AllEmbeddings`)
- Ollama with the `llama3.2:3b` model
- ngrok, or any HTTPS server, to expose the webhook

## How to run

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

## Example

| User sends | Bot replies |
| --- | --- |
| `ประวัติ` ("history") | A fixed Thai paragraph. It says the department was founded in 2550 BE (2007) and lists its research areas. |
| `สถานที่ตั้ง` ("location") | A location message with the title `ภาควิชาวิศวกรรมไฟฟ้า` ("Department of Electrical Engineering"). |
| `ภาควิชานี้ก่อตั้งปีไหน` ("What year was this department founded?") | An answer from `llama3.2:3b` based on `text02new.txt`, for example `ภาควิชาวิศวกรรมไฟฟ้า ก่อตั้งตั้งแต่ปี พ.ศ. 2550` ("The Department of Electrical Engineering was founded in 2550 BE (2007)."). |

The third answer is illustrative. The real answer depends on your `text02new.txt` and on the model.

## Project structure

- `chatbot.py`: the Flask app, the LINE handlers, and the retrieval chain.
- `project line chat bot.pdf`: the project slide deck.
- `docs/banner.png`: the banner image.

## Limits

- As committed, the script does not start, because of the `_name_` and `_main_` typos (see step 5).
- The LINE credentials are hard-coded placeholders. The code has no `.env` or environment variable support.
- `text02new.txt` is not in the repo. Without it, the app fails at startup.
- The vector store lives in memory. The app rebuilds it at every start.
- For `ประวัติ` ("history"), the code sends the fixed reply and then also runs the retrieval chain. The second `if` has the `else`, so the first keyword falls through to it. The second reply reuses the same reply token, which LINE accepts only once, so that reply fails.
- The webhook route catches every exception with a bare `except` and always returns `Hello Line Chatbot`. Invalid signatures and handler errors do not show up as errors.
- The bot handles text messages only.
- The code builds a new model client and chain for every message.
- The repo has no requirements file, so package versions are not pinned.

## Licence

This repository has no licence file, so default copyright applies.
