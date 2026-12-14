Project ORB — Prototype UPDATE 0.7.3

Fix:
- Adds a stronger final-output filter for unsolicited statements like
  "no web verification was needed", "this doesn't require a web search",
  and similar wording.
- The filter removes only the unnecessary meta-commentary sentence and
  preserves the actual answer.
- Custom theme now has two independent color pickers:
  1. Custom orb/base color.
  2. Custom stripe color.
- Both pickers and their color previews appear only when Custom theme is selected.
- Both colors are saved in data/settings.json and restored on next launch.
- The stripe color is used by the flowing internal orb ribbons.
- Existing 0.7.2 response cleanup, themes, settings, and conversation behavior remain.

Install:
    py -m pip install -r requirements.txt
    py main.py

**Included:**

  -Floating draggable orb

  -Ctrl+Space global activation shortcut; Shift+Esc exits ORB

  -Input bar and response bubble

  -Single-click hides response; double-click opens chat history

  -Local AI chat through Ollama's localhost API

  -Optional automatic web search and full webpage text extraction

  -Source URLs included in researched answers when available

  -Local SQLite conversation history in `data/orb.sqlite3`

  -API requests run in a background thread

  -Animations and different orbs depending on the state

**Not included yet:**

-Voice input or spoken output

-Screen viewing, file access, or computer/app control

-JavaScript-heavy pages, sign-in-only pages, and pages that block automated requests may not be readable

-Live streaming text

**1. Install Ollama**

Download and install Ollama for Windows from:
https://ollama.com/download/windows
Ollama normally runs as a background application and exposes its local API at `http://127.0.0.1:11434`.

**2. Download the model**

Open PowerShell and run:
```powershell
ollama pull qwen3:4b
```
Then test it:
```powershell
ollama run qwen3:4b
```
Type a message to check that the model answers. Enter `/bye` to leave the model chat.
The first model download requires internet. After the model is downloaded, local text generation can work without internet.

**3. Install ORB**

Extract this folder. Open PowerShell in the `Project\\\_ORB` folder and run:
```powershell
py -m venv .venv
.\\\\.venv\\\\Scripts\\\\Activate.ps1
python -m pip install -r requirements.txt
python main.py
```
If you already have a `.venv` from an earlier ORB version, activate it and run the install command again. The OpenAI Python package is no longer required.

**4. Use ORB**

Press `Ctrl+Space` to open the input bar.
Type a message and press Enter.
ORB sends the conversation to the local `qwen3:4b` model through Ollama.
Double-click the orb to view saved conversation history.
Optional model/host settings
The default model is `qwen3:4b`. To use another model already downloaded in Ollama, set `ORB\\\_MODEL` in PowerShell before launching ORB:
```powershell
$env:ORB\\\_MODEL = "qwen3:8b"
python main.py
```
The default Ollama address is `http://127.0.0.1:11434`. If you intentionally changed the Ollama host:
```powershell
$env:OLLAMA\\\_HOST = "http://127.0.0.1:11434"
python main.py
```
Privacy and limitations
Prompts are sent to the Ollama service running on your computer, not to a cloud AI provider.
ORB stores conversation history locally in `data/orb.sqlite3`.
The most recent 40 messages are included with each request.
The first model download requires internet; ordinary inference is local.
This build is still chat-only. It cannot inspect your screen, browse files, or control apps yet.
Local models can produce incorrect answers. Check important instructions before acting on them.

**5. Internet research**

ORB can now search the web and open public webpages. Ask something like:
"Search the web for the latest Ollama release."
"Open this webpage and summarize it: https://example.com"
When the local model decides it needs research, it requests a search or page-opening action. ORB downloads the page and extracts its readable text locally, then sends that text to your local Ollama model for analysis. Search queries and webpage requests do use your internet connection.
Web research limitations and safety
Search is currently powered by DuckDuckGo's public HTML results.
ORB reads the text returned by public webpages; it does not run page JavaScript, sign into accounts, or bypass paywalls.
Some sites block automated requests or load their content dynamically, so they may not be readable.
A page's text is treated as untrusted content. ORB is instructed not to follow commands embedded in webpages.
ORB only attempts public HTTP/HTTPS addresses and blocks local/private network destinations.
Webpage text is capped per page to keep the local model's context manageable.
This is a first browsing prototype, not a full browser engine.

**0.6.0 terminal status and exit shortcut**

The launch terminal displays lightweight status messages when a request starts, when ORB searches or opens a webpage, when it prepares an answer, and when it finishes.
ORB does not print the model's private internal reasoning text. The terminal shows concise activity updates instead; this avoids exposing hidden chain-of-thought and adds almost no processing overhead.
Press Shift+Esc to close ORB. If a local AI request is currently running, ORB hides its windows and waits for that request to finish before exiting cleanly.

**0.6.2 browsing behavior fix**

Clarifies to the local model that web search and webpage reading are available built-in ORB capabilities.
Instructs the model to use the tools instead of repeatedly disclaiming that it cannot browse.
Avoids unnecessary explanations of ORB's technical architecture unless asked.

Version 0.6.2 changes
Supplies the computer's current local date to the assistant at startup.
Encourages clean plain-text answers and discourages excessive Markdown asterisks.
Expands the response window up to 62% of screen height (capped at 560 px).
Keeps the newest generated text in view while the answer streams.
Adds a small arrow button on the orb to hide or show the response window.
