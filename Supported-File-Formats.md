# Supported File Formats

LocalizerAppMain supports a wide variety of localization and configuration files. Below is the detailed, accurate specification for how each format is handled.

## Summary Table

| Format | Extensions | Parser Behavior |
| :--- | :--- | :--- |
| **JSON** | `.json` | Parses standard key-value pairs. Nested objects are flattened with dot notation (e.g., `parent.child`). |
| **ARB** | `.arb` | Flutter Application Resource Bundle. Treats as JSON but automatically skips metadata keys starting with `@`. |
| **XML** | `.xml` | Optimized for Android `strings.xml`. Looks for `<string name="key">value</string>`. Falls back to `<key>value</key>` structure. |
| **YAML** | `.yaml`, `.yml` | Parses key-value pairs. Nested maps are flattened with dot notation. |
| **XLIFF** | `.xlf`, `.xliff` | Industry standard. Supports both XLIFF 1.2 (`<trans-unit>`) and XLIFF 2.0 (`<unit>` → `<segment>` → `<source>`/`<target>`). Bilingual extraction is supported. |
| **TMX** | `.tmx` | Translation Memory eXchange. Parses `<tu>` elements containing `<tuv>` with source and target `<seg>` values. Bilingual extraction is supported. |
| **RESX** | `.resx` | .NET Resource files. Extracts `<data name="key"><value>value</value></data>` pairs. |
| **Properties** | `.properties` | Java/Kotlin standard. Supports `key=value` and `key:value` syntax, line continuation (`\`), and common escape sequences (`\n`, `\t`, `\uXXXX`). |
| **CSV** | `.csv` | Comma-separated values. Assumes Column 1 = Key, Column 2 = Value. Delimiter is configurable (comma, semicolon, tab) in **Settings > File Handling**. |
| **Plain Text / Lang** | `.txt`, `.lang` | For `.lang`, first attempts to parse as XML-style (`<string name="key">value</string>`). If that fails, parses as `key=value` lines. Falls back to treating each line as both key and value (list-of-phrases). |
| **Word Document** | `.docx` | Extracts text content using the `docx_to_text` package. Each non-empty paragraph/line is treated as its own key-value pair. |

---

## Detailed Specifications

### JSON (`.json`)
*   **Parser**: `JsonParser`
*   **Behavior**: Reads the file as a JSON object. Recursively flattens nested structures. For example, `{"section": {"title": "Hello"}}` becomes a single entry with key `section.title` and value `Hello`.
*   **Value Types**: String values are stored directly. `num`, `bool`, and `null` values are converted to their string representation.

### ARB - Application Resource Bundle (`.arb`)
*   **Parser**: `ArbParser`
*   **Behavior**: Used by Flutter for internationalization. Parsed as JSON, but any keys starting with `@` (which typically contain metadata like descriptions or placeholders) are automatically **skipped**.

### XML (`.xml`)
*   **Parser**: `XmlParser`
*   **Behavior**:
    1.  **Primary Attempt (Android `strings.xml`)**: Scans for all `<string name="key">value</string>` elements.
    2.  **Fallback (Generic XML)**: If no `<string>` elements are found, it falls back to a generic `<key>value</key>` structure where the tag name is the key and the inner text is the value.

### YAML (`.yaml`, `.yml`)
*   **Parser**: `YamlParser`
*   **Behavior**: Parses the file as a YAML map. Nested keys are flattened with dots, similar to JSON. For example, `greetings:\n  hello: "World"` becomes `greetings.hello: World`.

### XLIFF - XML Localisation Interchange File Format (`.xlf`, `.xliff`)
*   **Parser**: `XliffParser`
*   **Supports Bilingual Extraction**: Yes.
*   **Behavior**: Supports both XLIFF 1.2 and 2.0 standards.
    *   It looks for `<unit>` elements (XLIFF 2.0) or `<trans-unit>` (XLIFF 1.2), extracting the `id` attribute as the key.
    *   Inside each unit, it navigates to `<segment>` → `<source>` and `<target>` to get the source text and the translated text.
    *   You can choose to extract either the source or target language via the comparison settings.

### TMX - Translation Memory eXchange (`.tmx`)
*   **Parser**: `TmxParser`
*   **Supports Bilingual Extraction**: Yes.
*   **Behavior**: Parses the `<body>` of a TMX file.
    *   Each `<tu>` (Translation Unit) contains multiple `<tuv>` (Translation Unit Variants), one for each language.
    *   The `tuid` attribute of the `<tu>` is used as the key. If `tuid` is not present, the source segment text is used as the key.
    *   Source and target languages are auto-detected from `srclang` header attributes.

### RESX - .NET Resource Files (`.resx`)
*   **Parser**: `ResxParser`
*   **Behavior**: Parses XML Structure specific to .NET. Looks for `<data name="key"><value>...</value></data>` structures. The `name` attribute is the key, and the text content of the nested `<value>` tag is the value.

### Properties (`.properties`)
*   **Parser**: `PropertiesParser`
*   **Behavior**:
    *   Supports `key=value` and `key:value` separators.
    *   Lines starting with `#` or `!` are treated as comments and ignored.
    *   Supports line continuation using a backslash (`\`) at the end of a line.
    *   Correctly unescapes common sequences: `\t`, `\n`, `\r`, `\\`, and Unicode escapes like `\uXXXX`.

### CSV - Comma-Separated Values (`.csv`)
*   **Parser**: `CsvParser`
*   **Behavior**:
    *   Uses the `csv` Dart package for robust parsing.
    *   **Default**: Column 1 is the Key, Column 2 is the Value.
    *   **Header Row**: If the file has more than one row, the first row is automatically skipped (assumed to be a header).
    *   **Delimiter**: Configurable in **Settings > File Handling** (comma, semicolon, or tab).

### Plain Text & Lang Files (`.txt`, `.lang`)
*   **Parser**: `PlainTextParser`
*   **Behavior**: A flexible parser for less structured files.
    1.  **XML-Style Detection**: First, it checks if the content matches the pattern `<string name="key">value</string>`. If so, it parses these elements.
    2.  **Key=Value Format**: If no XML is detected, it tries to parse `key=value` lines.
    3.  **List-of-Phrases Fallback**: If no `=` is found in a line, the entire line is treated as both the key and the value.
    *   Lines starting with `#` or `//` are treated as comments.

### Word Documents (`.docx`)
*   **Parser**: `DocxParser`
*   **Behavior**: Uses the `docx_to_text` package to extract plain text from the DOCX archive. Each non-empty line of extracted text is then treated as a unique entry, with the line content serving as both the key and the value. This is useful for comparing document drafts or translations.
