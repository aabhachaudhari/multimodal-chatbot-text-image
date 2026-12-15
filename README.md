# Multimodal Chatbot (Text + Image) with Google Gemini

A command-line chatbot that takes text questions and image files and answers them with the Google Gemini API.

## Problem

A text-only chatbot can't answer questions about a photo, screenshot or diagram. This project wraps a multimodal LLM in a small terminal app so one session can handle both text conversation and image questions.

## How it works

```mermaid
flowchart LR
    U[User in terminal] --> A[app.py<br/>command loop]
    A -- text --> T[chat_text<br/>start_chat with history]
    A -- /image path question --> V[image_handler<br/>validate + read bytes]
    V --> I[chat_image<br/>generate_content with image]
    T --> G[(Gemini API)]
    I --> G
    G --> A
    A --> H[In-memory history list]
    H --> T
```

- `app.py` reads the API key from `.env`, runs the input loop and routes commands.
- `utils/gemini_helper.py` creates the Gemini model and sends text (with prior history) or an image plus a question.
- `utils/image_handler.py` checks the file extension and reads the image bytes.

## Features (as implemented)

- Text chat. Earlier text turns are passed back to Gemini, so follow-up questions have context.
- Image questions with `/image <path> <question>`. If no question is given, it asks Gemini to describe the image.
- Supported image types: `.jpg`, `.jpeg`, `.png`, `.webp`, `.gif`.
- `/clear` resets the conversation history; `/quit` or `/exit` ends the session.
- API errors and missing files are caught and shown as messages instead of crashing the loop.

## Tech stack

Python 3.10+, Google Gemini API (`google-generativeai` SDK), Pillow, python-dotenv, colorama.

## Project structure

```text
multimodal-chatbot-text-image/
├── app.py                  # CLI loop and command routing
├── utils/
│   ├── gemini_helper.py    # Gemini client, text chat, image chat
│   └── image_handler.py    # extension check and file loading
├── assets/                 # sample image for testing
├── screenshots/            # terminal screenshots
├── requirements.txt
└── .gitignore              # excludes .env and venv/
```

## Setup

```bash
git clone https://github.com/aabhachaudhari/multimodal-chatbot-text-image.git
cd multimodal-chatbot-text-image
python -m venv venv
# Windows: venv\Scripts\activate    macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

### Environment variables

Create a `.env` file in the project folder (it is git-ignored):

```
GEMINI_API_KEY=your_api_key_here
```

Get a key from Google AI Studio. Never commit this file.

## Run

```bash
python app.py
```

| Command | What it does |
|---|---|
| any text | chat with the model |
| `/image photo.jpg What is in this picture?` | ask a question about an image |
| `/clear` | clear conversation history |
| `/quit` or `/exit` | exit |

## Screenshots

![Chatbot start](screenshots/chatbot_start.png)
![Text chat](screenshots/text_chat.png)
![Image analysis](screenshots/image_analysis.png)

## Limitations

- Image questions are sent on their own: the image call does not include earlier conversation history, although its question and answer are added to history afterwards.
- History is kept in memory only and is lost when the program exits.
- The model name is hard-coded in `utils/gemini_helper.py`.
- Uses the `google-generativeai` SDK, which Google has replaced with the newer `google-genai` SDK.
- Image paths containing spaces are not supported by the `/image` command parser.
- No automated tests yet.

## Future improvements

- Migrate to the `google-genai` SDK and make the model name configurable.
- Include history in image questions.
- Unit tests for command parsing and image loading.
- A Streamlit web interface.
