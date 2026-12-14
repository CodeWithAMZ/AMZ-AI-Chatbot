# AMZ AI ChatBot

A lightweight desktop AI chatbot built with **Python** and **Flet**. It connects to an OpenAI-compatible chat completions API and lets you send messages and view AI responses in a simple desktop interface.

## Features

- Desktop interface built with Flet
- Chat completions through an OpenAI-compatible API
- Configurable model and API endpoint
- Custom system instruction for the assistant
- Message timestamps and a `Thinking...` status

## Project Structure

```text
AMZ-AI-Chatbot/
├── main.py
└── config.py
```

## Requirements

- Python 3.10+
- Flet 0.28.3
- Requests

Install the dependencies:

```bash
pip install flet==0.28.3 requests
```

## API Configuration

**You must provide your own API key to use this application.** The repository does not provide a shared API key.

1. Get an API key from your API provider.
2. Open the `config.py` file.
3. Find the `API_KEY` setting near the top of the file.
4. Replace the placeholder with your own key:

   ```python
   API_KEY = "YOUR_API_KEY"
   ```

The API endpoint and model are configured in the same file:

```python
API_URL = "https://api.xkiro.com/v1/chat/completions"
MODEL = "qwen/qwen3.8-omni-flash:free"
```

You normally only need to change `API_KEY`. If your provider gives you a different endpoint or model name, update `API_URL` or `MODEL` accordingly.

> **Security:** Never publish your real API key, commit it to GitHub, or share it in screenshots. Keep your personal key private. If you accidentally publish a key, revoke it with your provider and create a new one.

## Run

After configuring your API key, run:

```bash
python main.py
```

## License

This project is licensed under the [MIT License](LICENSE). You are free to use, modify, and distribute it under the terms of that license. The copyright and license notice must be retained.

## Built With

- Python
- Flet
- Requests
- OpenAI-compatible Chat Completions API

---

Created by **AMZ (CodeWithAMZ)**.
