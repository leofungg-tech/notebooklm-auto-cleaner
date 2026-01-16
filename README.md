# NotebookLM Note Cleaner 🧹

> **"Say No to Repetitive Work!"**

A Python automation script designed to bridge the gap between **Google NotebookLM** and your Second Brain (Obsidian, Notion, etc.). This tool automatically cleans citations, formats headers, and adds metadata to your AI-generated notes, transforming raw output into structured knowledge in seconds.

## 🚀 The Problem
NotebookLM is a powerful RAG (Retrieval-Augmented Generation) tool, but its output is a "silo."
- Copy-pasting results leaves you with broken formatting.
- Citation markers (e.g., `[1]`, `[1, 2]`) clutter the text.
- Metadata is missing, making future retrieval difficult.

Manual formatting dilutes your time value. This project automates the role of the "Reviewer," letting you focus on thinking rather than formatting.

## ✨ Features
1.  **Citation Cleaning**: Automatically removes NotebookLM reference numbers (e.g., `[1]`).
2.  **Smart Headers**: Converts bolded lines (e.g., `**Key Concept**`) into Markdown H3 headers (`### Key Concept`).
3.  **Auto-Frontmatter**: Adds YAML metadata (Date, Tags, Source) for better indexing in tools like Obsidian.
4.  **Clipboard-Based**: Works instantly—just Copy, Run Script, and Paste.

## 🛠️ Installation

### Prerequisites
- Python 3.x installed on your system.

### Steps
1.  Clone this repository or download the files.
2.  Install the required dependency (`pyperclip`):
    ```bash
    pip install -r requirements.txt
    ```

## ⚡ Usage Workflow

Follow this **10-Second Process** to maintain your flow state:

1.  **Read & Ask**: Generate an answer in NotebookLM.
2.  **The Trigger**: Select the text and copy it (`Cmd+C` / `Ctrl+C`).
3.  **Run Script**: Run the Python script:
    ```bash
    python clean_notebooklm.py
    ```
    *(Pro Tip: Bind this command to a hotkey using Raycast, Alfred, or AutoHotkey for one-click efficiency).*
4.  **The Archive**: Paste (`Cmd+V` / `Ctrl+V`) directly into Obsidian or Notion.
5.  **The Link**: The script automatically adds a title and date. You just need to link it to your existing projects.

## 🧪 Testing the Script

To ensure the script is working correctly, follow these steps:

1.  **Prepare Test Data**: Copy the following text, including the citations and the bolded line, to your clipboard:

    ```text
    This is a sample text from NotebookLM. It demonstrates the cleaning process.

    **This is a Header**

    Here is another paragraph with multiple citations. The script should handle this correctly.
    ```

2.  **Run the Cleaner**: Open your terminal or command prompt, navigate to the project directory, and run the script:
    ```bash
    python clean_notebooklm.py
    ```
    You should see the message: `✅ Processing complete! Cleaned text is in your clipboard.`

3.  **Verify the Output**: Open any text editor (like Notepad, VS Code, or even a new Obsidian note) and paste the content from your clipboard (`Ctrl+V` or `Cmd+V`). The pasted content should look like this:

    ```markdown
    ---
    created: YYYY-MM-DD
    tags: [NotebookLM, AI-Research]
    source: generated-by-ai
    ---

    # NotebookLM Insights (YYYY-MM-DD)

    This is a sample text from NotebookLM . It demonstrates the cleaning process.

    ### This is a Header

    Here is another paragraph with multiple citations . The script should handle this correctly.
    ```
    *(Note: `YYYY-MM-DD` will be replaced with the current date).*

4.  **Confirmation**: If your output matches the format above (citations removed, header formatted, and metadata added), the script is working perfectly!

5.  ## ⚠️ Disclaimer

This script is provided "as is" for educational and experimental purposes only. The author assumes no liability for any damages or unforeseen issues arising from its use.

You are solely responsible for your use of this tool and for complying with the terms of service of any third-party applications, including Google NotebookLM. Use at your own risk.

## 📝 License
Free to use and modify. Happy researching!
