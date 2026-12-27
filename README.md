# ai-notepad
# AI Notepad (`ai-notepad`)

A lightweight, native Windows desktop notepad with multi-provider AI streaming (**Google Gemini**, **OpenAI**, **Anthropic Claude**, **OpenAI-Compatible APIs**, and **100% Offline Ollama**).

## Download & Installation (Windows 10 / 11)

1. Go to the **[Releases](../../releases)** page on the right side of this repository.
2. Download **`ai-notepad_0.1.0_x64-setup.exe`** (standard Windows installer) or **`ai-notepad_0.1.0_x64_en-US.msi`**.
3. Run the installer and launch **AI Notepad** from your Start Menu.

> **Windows SmartScreen Note:** Because `v0.1.0` is an independent release without a paid commercial signing certificate, Windows Defender SmartScreen may show *"Windows protected your PC"* on first launch. Click **More info → Run anyway** to proceed.

---

## Local-First Storage & Why It Matters

Unlike browser-based AI chat interfaces that trap your conversations inside a single vendor's cloud history, `ai-notepad` saves all your files strictly on your local Windows drive as clean, standard `.md` or `.txt` files and encrypts your API keys inside the **Windows Credential Manager**—never stored on an AI provider's cloud workspace.

### Key Benefits of Local-First AI Documents
* **Zero Re-Uploading:** Your notes, code, and documentation stay right on your PC. You never have to repeatedly upload or paste the same files into a chat window every time you start a session.
* **Seamless Multi-Model Collaboration on One File:** Because your document lives locally, you can draft an idea with Google Gemini, switch the dropdown in the exact same tab to Claude Sonnet to critique it, and finish editing offline with Ollama—all on the same file.
* **Full Ownership & Portability:** Your work is saved as standard Markdown/Text with lightweight `<!-- [ AI: model ] -->` and `<!-- [ /AI ] -->` tags, ready to open in VS Code, Git, Obsidian, or any text editor.

---

## Key Features & Examples

### 1. Classic Windows Notepad Menu Bar (`File | Edit | AI | Help`)
A familiar top-level menu bar with dark-mode dropdowns and keyboard shortcut labels:
* **File:** New Tab (`Ctrl+T`), New Window (`Ctrl+Shift+N`), Open (`Ctrl+O`), Save (`Ctrl+S`), Save As (`Ctrl+Shift+S`), Close Tab (`Ctrl+W`).
* **Edit:** Undo (`Ctrl+Z`), Redo (`Ctrl+Y`), Cut (`Ctrl+X`), Copy (`Ctrl+C`), Paste (`Ctrl+V`), Select All (`Ctrl+A`).
* **AI:** Run AI / Stop (`Ctrl+Enter`), Edit Selection (`Ctrl+K`), Manage Custom Models, and API Keys & Settings.
* **Help:** View the in-app Keyboard Shortcuts reference (`F1`) or open the built-in `README.md` directly inside a tab.

### 2. Multi-Provider AI Execution & Real-Time Streaming (`Ctrl + Enter`)
Run any prompt or document directly against your chosen AI provider with token-by-token live streaming and an instant **Stop (`Ctrl + Enter`)** control.
* **Example:** Type `"Write a Python script that monitors CPU usage every 5 seconds."` in the editor and press `Ctrl + Enter`. The AI streams its response beneath a `<!-- [ AI: model ] -->` marker. Press `Ctrl + Enter` again mid-stream if you want to abort early.

### 3. Cross-Model Handoff in One Document
Switch AI models mid-document using the top dropdown—your entire local note (including previous AI outputs) becomes the context for the next model.
* **Example:**
  1. Select **Gemini 3.5 Flash Lite** and generate an initial project outline (`Ctrl + Enter`).
  2. Switch the dropdown in the same tab to **Ollama Local (Offline)** or **Claude Sonnet 4.5**.
  3. Type `"Review the outline above and list 5 edge cases we missed."` at the bottom and press `Ctrl + Enter`.

### 4. Inline Selection Edit (`Ctrl + K`)
Highlight any specific paragraph, sentence, or code block to rewrite or fix only that selection without touching the rest of your file.
* **Example:**
  1. Highlight a 10-line function in your note.
  2. Press `Ctrl + K` (or click **Edit Selection** / **AI → Edit Selection...**).
  3. Type `"Add try/except error handling and type hints"` and press `Enter`.
  4. The AI streams the replacement directly over your highlighted lines while leaving surrounding text intact.

### 5. Two-Tone Color Syntax Highlighting (Plain-Text Safe)
A synchronized backdrop layer visually separates your writing from AI responses while keeping saved files 100% pure plain text:
* **Cyan-Blue (`#9cdcfe`):** Your own prompts, notes, and manual edits.
* **Warm Sand-Yellow (`#dcdcaa`):** AI-generated responses.
* **Muted Green (`#6a9955`):** `<!-- [ AI: ... ] -->` and `<!-- [ /AI ] -->` history markers.

### 6. Add & Manage Custom Models (Persistent Model Manager)
Add any newly released cloud, local, or OpenAI-compatible model permanently to your dropdown without editing code or retyping model IDs every session.
* **What it is:** A built-in model manager (**AI → Manage Custom Models...** or **Manage Custom Models...** at the bottom of the model dropdown) that saves your custom models locally and lists them under a dedicated **Saved Custom Models** group in the dropdown.
* **How to use it:**
  1. Open **AI → Manage Custom Models...** (or select **Manage Custom Models...** from the model dropdown).
  2. Choose the **Provider** (`gemini`, `openai`, `anthropic`, `compatible`, or `ollama`).
  3. Enter the exact **Model ID** (for example: `gemini-3.5-pro`, `gpt-4.1`, `claude-sonnet-4-5`, `deepseek/deepseek-chat`, or `qwen2.5-coder`).
  4. Enter an optional **Display Label** (e.g., `DeepSeek V3 (OpenRouter)`).
  5. Click **Add / Save Model**. It is immediately selected and saved for future sessions. You can remove outdated models anytime from the same list.

### 7. OS-Encrypted API Keys & Secrets Storage
Your API keys are protected at the operating-system level rather than stored as plain-text files:
* **Windows Credential Manager Integration:** When running on Windows, `ai-notepad` encrypts and stores your Gemini, OpenAI, Anthropic, and OpenAI-Compatible API keys directly inside the native **Windows Credential Manager** (`com.ainotepad.app`).
* **Automatic Legacy Migration & Status Badge:** If you previously saved keys in local storage, `ai-notepad` automatically migrates them into Windows Credential Manager on startup and clears the unencrypted copy. Open **API Keys** (**AI → API Keys & Settings...**) to verify the **Windows Credential Manager** badge and use the eye toggle to inspect or update your keys safely.

### 8. Browser-Style Tabs, Multi-Window & Auto-Save Session Restore
* **Multi-Tab Workspace:** Open multiple notes side-by-side (`Ctrl + T`), cycle tabs (`Ctrl + Tab`), and track unsaved edits via the dot indicator (`Ctrl + W` warns before closing dirty tabs).
* **Automatic Session Restore:** Open tabs, unsaved drafts, and per-tab model choices are automatically saved locally and restored the next time you launch `ai-notepad`.
* **Side-by-Side Windows (`Ctrl + Shift + N`):** Launch independent clean windows for split-screen note-taking.

### 9. Native File Save & Open (`Ctrl + S` / `Ctrl + O`)
Save any tab natively to Windows as `.md` or `.txt` (`Ctrl + S` / `Ctrl + Shift + S`) and reopen existing files (`Ctrl + O`) with full AI conversation history preserved.

---

## Keyboard Shortcuts Reference

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + Enter` | Run AI on the current note (or Stop active stream) |
| `Ctrl + K` | Edit highlighted text inline with a custom instruction |
| `Esc` | Cancel and close the inline selection edit bar or open menus |
| `Ctrl + T` | Open a new tab |
| `Ctrl + W` | Close the active tab (prompts if unsaved) |
| `Ctrl + Tab` | Switch to the next open tab |
| `Ctrl + S` | Save active tab to disk |
| `Ctrl + Shift + S` | Save As (`.md` or `.txt`) |
| `Ctrl + O` | Open an existing `.md` or `.txt` file into a tab |
| `Ctrl + Shift + N` | Open a new independent window |
| `F1` | Open the in-app Keyboard Shortcuts reference |

---

## Setup Guide: Adding API Keys, Custom Endpoints & Local Ollama

All secrets are encrypted in your local **Windows Credential Manager** and sent only to the provider you select.

### A. Adding Cloud & OpenAI-Compatible API Keys
1. Open `ai-notepad` and click **API Keys** (or **AI → API Keys & Settings...**).
2. Paste one or more keys from your provider dashboards:
   * **Google Gemini:** Get a key (`AIza...` or `AQ...`) from Google AI Studio: https://aistudio.google.com/apikey
   * **OpenAI:** Get a key (`sk-...`) from the OpenAI API Keys Dashboard *(requires active API billing credits)*: https://platform.openai.com/api-keys
   * **Anthropic (Claude):** Get a key (`sk-ant-...`) from the Anthropic Console: https://console.anthropic.com/settings/keys
   * **OpenAI-Compatible (OpenRouter, Groq, LM Studio, Together, etc.):** Enter your endpoint's **Base URL** (defaults to `https://openrouter.ai/api/v1`) and your API key, then add your model IDs under the `compatible` provider in **Manage Custom Models**.
   * **GitHub Models (Copilot):** Enter `https://models.github.ai/inference` as the **Base URL**, paste a GitHub Personal Access Token (`models: read`), and add models like `openai/gpt-4.1` under the `compatible` provider in **Manage Custom Models**.
3. Click **Save Keys**.

### B. Installing Ollama for 100% Free & Offline Local AI
Run models locally on your Windows 11 PC with zero internet connection or API keys:

1. **Install Ollama:**
   Download from https://ollama.com/download or run in PowerShell:
   ```powershell
   winget install Ollama.Ollama
   ```
2. **Download a Local Model:**
   Open a new terminal (or add Ollama to your session `PATH`) and pull a model:
   ```powershell
   $env:Path += ";$env:LOCALAPPDATA\Programs\Ollama"
   ollama pull llama3.2
   ```
3. **Run Offline in `ai-notepad`:**
   * Ollama runs automatically in the background at `http://localhost:11434`.
   * Select **Ollama Local (Offline)** from the model dropdown in `ai-notepad`.
4. **You can enter any other pulled Ollama model name (e.g., mistral, codellama, gemma2) inside API Keys → Ollama Local Model Name, or save multiple local models permanently via Manage Custom Models... (ollama:mistral).
