# AI Debugger 🚀

AI Debugger is a powerful tool designed to help developers automatically fix code errors using Large Language Models (LLMs). It consists of a **VSCode Extension** and a **FastAPI Backend**.

## Project Components

- **[Debugger_Extension](./Debugger_Extension)**: A VSCode extension that captures errors and provides suggested fixes directly in the editor.
- **[Debugger_Backend](./Debugger_Backend)**: A Python FastAPI service that uses LLMs (via Groq/OpenAI) to analyze code and generate explanations and fixes.

---

## Getting Started

### 1. Backend Setup
The backend requires a Python environment and an API key from Groq.

1. Navigate to the backend directory:
   ```bash
   cd Debugger_Backend
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Configure your environment:
   Create a `.env` file and add your Groq API key:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   ```
4. Run the server:
   ```bash
   python main.py
   ```
   The backend will start at `http://localhost:8000`.

### 2. Extension Setup
1. Navigate to the extension directory:
   ```bash
   cd Debugger_Extension
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Compile the extension:
   ```bash
   npm run compile
   ```
4. Run in VSCode:
   - Open the `Debugger_Extension` folder in VSCode.
   - Press `F5` to open a new "Extension Development Host" window.

---

## Features
- 🤖 **AI-Powered Fixes**: Uses Groq-powered LLMs for lightning-fast code analysis.
- ⚡ **Seamless Integration**: Fixed code snippets can be accepted or discarded with a single click in VSCode.
- 📝 **Detailed Explanations**: Understand *why* the code was failing and how the fix works.

## Usage
1. In the Extension Development Host window, open a file with an error.
2. Select the code snippet or place your cursor on the error line.
3. Use the command `extension.fixError` (shortcut: `Ctrl+Shift+K`) to request a fix.
4. Review the suggestion and click **Accept Fix** or **Discard**.
