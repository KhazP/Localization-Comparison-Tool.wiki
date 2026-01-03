# User Guide

This guide covers the essential workflows of **LocalizerAppMain**.

## 🚀 Getting Started

1.  **Launch**: Run `LocalizerAppMain.exe`.
2.  **Theme**: The app defaults to your system theme. You can toggle between Light, Dark, and AMOLED in the **Settings** tab.

## 📊 Comparing Files

### Basic Comparison
The **Basic View** is the default landing page.
1.  **Select Files**: Drag and drop your "Source" (e.g., `en.json`) and "Target" (e.g., `es.json`) files into the designated boxes.
2.  **Compare**: Click the "Compare Files" button.
3.  **Review**: The results will appear below, categorized by:
    *   **Added**: Keys present in Source but missing in Target.
    *   **Removed**: Keys present in Target but missing in Source.
    *   **Modified**: Keys present in both but with different values.

### Advanced Diff
For a deeper analysis, switch to the **Advanced** tab after loading files.
*   **Row-by-Row View**: See every key side-by-side.
*   **Filters**: Use the top bar to filter by "Added", "Removed", or "Modified".
*   **Search**: Use the search bar to find specific keys or values.

## 📁 Batch Processing (Directories)

Use the **Files** tab to compare entire folders.
1.  **Select Directories**: Choose a Source Directory and a Target Directory.
2.  **Auto-Matching**: The app will attempt to match files with the same names.
3.  **Manual Matching**: If file names differ, click "Match Files" to manually pair them.
4.  **Batch Compare**: Click "Compare All" to generate a summary report for all pairs.

## ⚙️ Settings Configuration

### AI Services
Configure **Gemini** for AI-assisted translations.
1.  Go to **Settings > AI Services**.
2.  Enter your Google Gemini API Key.
3.  (Optional) Adjust "Temperature" (creativity) and "Max Tokens" (length).

### File Handling
*   **Encodings**: If your files show garbage characters, try changing the "Default Encoding" to `UTF-8` or `ISO-8859-1`.
*   **Ignored Patterns**: Add Regex patterns here to exclude specific keys (e.g., `^meta_.*` to ignore metadata keys).
