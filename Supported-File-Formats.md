# Supported File Formats

LocalizerAppMain supports a wide variety of localization and configuration files. Below is the detailed specification for how each format is handled.

## Summary Table

| Format | Extensions | Key Structure | Notes |
| :--- | :--- | :--- | :--- |
| **JSON** | `.json`, `.arb` | Key-Value pairs | Nested objects are flattened (e.g., `parent.child`). Supports ARB meta info. |
| **XML** | `.xml` | `<string name="key">value</string>` | Standard Android format. |
| **XLIFF** | `.xlf`, `.xliff` | `<trans-unit id="key">` | Industry standard 1.2/2.0 support. |
| **CSV** | `.csv` | Column-based | Configurable delimiter. First column is Key, second is Value by default. |
| **YAML** | `.yaml`, `.yml` | Key-Value pairs | Nested keys flattened with dots. |
| **Properties** | `.properties` | `key=value` | Java/Kotlin standard. Supports comments. |
| **RESX** | `.resx` | `<data name="key">` | .NET standard. |
| **TMX** | `.tmx` | Translation Memory | Parsed for source/target variants. |
| **Text** | `.txt`, `.lang` | Line-based | Treated as list-of-phrases unless specified otherwise. |
| **Word** | `.docx` | Paragraph-based | extracted text paragraphs are treated as keys. |

## Detailed Specifications

### JSON & ARB (`.json`, `.arb`)
*   **Parsing**: The parser flattens nested JSON objects.
    *   Example: `{"section": {"title": "Hello"}}` becomes key `section.title` with value `Hello`.
*   **ARB Support**: Application Resource Bundle files are treated as JSON. Metadata keys (starting with `@`) are currently treated as standard keys unless configured otherwise in filters.

### XML (`.xml`)
*   **Target**: Optimized for Android `strings.xml`.
*   **Structure**: Looks for `<string name="key">value</string>` elements.
*   **Attributes**: `translatable="false"` attributes are respected if the "Ignore non-translatable" setting is enabled (check Settings).

### CSV (`.csv`)
*   **Configuration**: You can change the delimiter (comma, semicolon, tab) in **Settings > File Handling**.
*   **structure**: The app assumes:
    *   **Column 1**: Key
    *   **Column 2**: Value
    *   *Note: Headers are detected automatically if present.*

### Properties (`.properties`)
*   **Standard**: ISO-8859-1 (Latin-1) is the default, but UTF-8 is supported via Settings.
*   **Syntax**: Supports `key=value`, `key:value`, and multi-line values with backslash `\`.
