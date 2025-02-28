# LocalizerAppMain Documentation

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Getting Started](#getting-started)
4. [Installation](#installation)
5. [Screenshots](#screenshots)
6. [File Comparison Logic](#file-comparison-logic)
7. [Results Processing](#results-processing)
8. [Performance Optimizations](#performance-optimizations)
9. [Keyboard Navigation](#keyboard-navigation)
10. [Accessibility Features](#accessibility-features)
11. [Directory Comparison](#directory-comparison)
12. [Themes & Customization](#themes--customization)
13. [Roadmap and Future Development](#roadmap-and-future-development)
14. [Code Style](#code-style)
15. [Testing](#testing) 
16. [Review Process](#review-process)
17. [FAQ](#faq)
18. [Troubleshooting](#troubleshooting)

## Overview

**An Open-Source Localization File Comparison Tool**

A modern, cross-platform tool built with [Flet](https://flet.dev/) for comparing and analyzing localization files. This tool helps streamline the localization process by making it easy to identify differences between translation files.

## Features

- **Multi-Format Support**: Works with CSV, XML, JSON, YAML, .lang, and more
- **Comparison Analysis**: Quickly see added, missing, and unchanged strings
- **Machine Translation**: Optional integration with Google Cloud Translation API
- **Customizable UI**: Multiple themes and accessibility options
- **Cross-Platform**: Works on Windows, macOS, and Linux

## Getting Started

1. Select source and target localization files
2. Configure comparison settings if needed
3. Click "Compare" to analyze differences
4. View results organized by namespace
5. Filter results as needed

## Installation

### Windows
1. Download the latest `.exe` installer from the [Releases page](https://github.com/KhazP/LocalizerAppMain/releases)
2. Run the installer and follow the prompts
3. Launch the application from the Start Menu

### From Source
1. Clone the repository: `git clone https://github.com/KhazP/LocalizerAppMain.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Run the application: `python main.py`

## Screenshots

![Main Application](https://github.com/KhazP/LocalizerAppMain/blob/main/main_application.png?raw=true)
![Comparison Results](https://github.com/KhazP/LocalizerAppMain/blob/main/comparison_results.png?raw=true)
![History Dialog](https://github.com/KhazP/LocalizerAppMain/blob/main/history_dialog.png?raw=true)
![Settings Dialog](https://github.com/KhazP/LocalizerAppMain/blob/main/settings_dialog.png?raw=true)

## File Comparison Logic

The core functionality of LocalizerAppMain is analyzing differences between localization files, implemented primarily in logic.py and related modules.

### Comparison Process

The file comparison follows these steps:

1. **Parse Files**: Convert source and target files into key-value dictionaries
2. **Extract Keys**: Identify all unique keys across both files
3. **Compare Keys**: Find keys present in source but not target (missing)
4. **Compare Keys**: Find keys present in target but not in source (obsolete)
5. **Compare Values**: For keys in both files, compare the values
6. **Format Results**: Generate a human-readable comparison report

### Key Comparison Functions

#### `parse_content_by_ext()`
Detects file format and delegates to the appropriate parser:

```python
def parse_content_by_ext(content: str, extension: str) -> Dict[str, str]:
    """Parse content based on file extension."""
    if extension.lower() in ('.json'):
        parser = JSONParser()
    elif extension.lower() in ('.xml', '.resx'):
        parser = XMLParser()
    elif extension.lower() in ('.csv'):
        parser = CSVParser()
    # ... other parsers
    else:
        raise ValueError(f"Unsupported file extension: {extension}")
        
    return parser.parse(content)
```

#### `compare_translations()`
Core function that compares two translation dictionaries:

```python
def compare_translations(
    target_dict: Dict[str, str],
    source_dict: Dict[str, str],
    ignore_case: bool = False,
    ignore_whitespace: bool = False,
    is_gui: bool = False,
    # ... other parameters
):
    """
    Compare two translation dictionaries and return formatted results.
    """
    # Implementation details
```

#### `translate_missing_keys()`

```python
def translate_missing_keys(source_dict, target_dict, source_lang, target_lang, api_key, progress_callback=None):
    """
    Translate missing keys from source to target language.
    
    Args:
        source_dict: Source translations
        target_dict: Target translations
        source_lang: Source language code
        target_lang: Target language code
        api_key: Google Cloud API key
        progress_callback: Function to call with progress updates
        
    Returns:
        Tuple of updated target dict and list of error messages
    """
    # ... implementation ...
```

## Results Processing

The comparison results are formatted for display:

1. **Line-by-line format**: Each key gets a prefix indicating its status
   - `+` for additions (in source but not target)
   - `-` for removals (in target but not source)
   - `~` for modifications (different values)
   - No prefix for identical entries

2. **Grouping by namespace**: Keys are grouped by their namespace for better organization
   - `common.cancel: Cancel` and `common.ok: OK` are grouped under "common"
   - Results are sorted alphabetically within groups

## Performance Optimizations

For large files, several optimizations are implemented:

### Task Manager

The `TaskManager` handles asynchronous operations to keep the UI responsive:

```python
class TaskManager:
    def __init__(self):
        self._tasks = {}
        self._next_task_id = 1
    
    def start_task(self, task_func, *args, **kwargs):
        """Start a new background task."""
        task_id = str(self._next_task_id)
        self._next_task_id += 1
        
        def task():
            # Execute task_func with provided arguments
            # Store result when complete
            try:
                result = task_func(*args, **kwargs)
                self._tasks[task_id] = {'status': 'completed', 'result': result}
            except Exception as e:
                self._tasks[task_id] = {'status': 'error', 'error': str(e)}
        
        thread = threading.Thread(target=task)
        thread.start()
        
        # Store initial task state
        self._tasks[task_id] = {'status': 'running'}
        
        return task_id
        
    def is_task_complete(self, task_id):
        """Check if a task is complete."""
        if task_id not in self._tasks:
            return True
        return self._tasks[task_id]['status'] in ['completed', 'error']
        
    def get_task_status(self, task_id):
        """Get the status and result of a task."""
        if task_id not in self._tasks:
            return {'status': 'unknown'}
        return self._tasks[task_id]
```

### History Manager

The `history_manager` tracks comparison history:

```python
class HistoryManager:
    HISTORY_FILE = "data/history.json"
    MAX_ENTRIES = 100
    
    def __init__(self):
        self._history = self._load_history()
        
    def _load_history(self):
        """Load comparison history from disk."""
        try:
            if os.path.exists(self.HISTORY_FILE):
                with open(self.HISTORY_FILE, 'r') as f:
                    return json.load(f)
            return []
        except Exception:
            return []
```

### File Cache Service

The `FileCacheService` improves performance by caching file contents:

```python
class FileCacheService:
    def __init__(self, max_cache_size=100, max_cache_age=600):
        self._file_cache = {}
        self._max_cache_size = max_cache_size
        self._max_cache_age = max_cache_age
    
    def _is_cache_valid(self, filepath: str) -> bool:
        """Check if cached file content is still valid"""
        if filepath not in self._file_cache:
            return False
            
        cached_mtime = self._file_cache[filepath][1]
        current_mtime = os.path.getmtime(filepath)
        
        # Check if file was modified since caching
        if current_mtime != cached_mtime:
            return False
        
        # Check if cache is too old
        cache_age = time.time() - self._file_cache[filepath][3] if len(self._file_cache[filepath]) > 3 else 0
        if cache_age > self._max_cache_age:
            return False
            
        return True
```

### File Processing Service

The `FileProcessingService` handles asynchronous file operations:

```python
class FileProcessingService:
    def __init__(self):
        self._tasks = {}
        self._next_task_id = 1
        
    def compare_files_async(self, source_path, target_path, config, progress_callback=None):
        """Start asynchronous file comparison."""
        task_id = str(self._next_task_id)
        self._next_task_id += 1
        
        def task():
            try:
                # Read files
                with open(source_path, 'r', encoding='utf-8') as f:
                    source_content = f.read()
                with open(target_path, 'r', encoding='utf-8') as f:
                    target_content = f.read()
                    
                # Parse content
                ext_source = Path(source_path).suffix.lower()
                ext_target = Path(target_path).suffix.lower()
                
                source_result = logic.parse_content_by_ext(source_content, ext_source)
                target_result = logic.parse_content_by_ext(target_content, ext_target)
                
                # Extract dictionaries and line numbers
                source_dict = source_result["translations"] if isinstance(source_result, dict) else source_result
                target_dict = target_result["translations"] if isinstance(target_result, dict) else target_result
                
                source_lines = source_result.get("line_numbers", {}) if isinstance(source_result, dict) else {}
                target_lines = target_result.get("line_numbers", {}) if isinstance(target_result, dict) else {}
                
                # Compare translations
                comparison_result = logic.compare_translations(
                    target_dict,
                    source_dict,
                    ignore_case=config["ignore_case"],
                    ignore_whitespace=config["ignore_whitespace"],
                    is_gui=True,
                    include_summary=True,
                    compare_values=config["compare_values"],
                    ignore_patterns=config["ignore_patterns"],
                    log_missing_keys=config["log_missing_strings"],
                    auto_fill_missing=config["auto_fill_missing"]
                )
                
                # Calculate statistics
                missing_keys = len(set(source_dict.keys()) - set(target_dict.keys()))
                obsolete_keys = len(set(target_dict.keys()) - set(source_dict.keys()))
                total_keys = len(source_dict)
                
                # Store results
                self._tasks[task_id] = {
                    'status': 'completed',
                    'result': {
                        'comparison': comparison_result,
                        'source_dict': source_dict,
                        'target_dict': target_dict,
                        'source_lines': source_lines,
                        'target_lines': target_lines,
                        'stats': {
                            'total_keys': total_keys,
                            'missing_keys': missing_keys,
                            'obsolete_keys': obsolete_keys
                        }
                    }
                }
            except Exception as e:
                self._tasks[task_id] = {
                    'status': 'error',
                    'error': str(e)
                }
                
        # Start the task in a thread
        thread = threading.Thread(target=task)
        thread.daemon = True
        thread.start()
        
        return task_id
```

### UI Component Architecture

| Component | Role | Main File |
|-----------|------|-----------|
| App | Main application container | `flet_gui.py` |
| FileInputComponent | Source/target selection | `components/file_input.py` |
| StatsPanelComponent | Statistics display | `components/stats_panel.py` |
| ResultsViewComponent | Comparison output | `components/results_view.py` |
| SettingsDialog | Configuration options | `components/settings_dialog.py` |
| History Dialog | Shows comparison history | `components/history_dialog.py` |

Each component maintains its own internal state and UI elements while communicating with the main App class through a reference passed during initialization.

### File Input Component

The File Input Component handles the selection and validation of source and target localization files.

#### Structure

Located in `components/file_input.py`, this component:
- Creates file selection UI for source and target files
- Integrates with the FilePicker API
- Provides file previews
- Validates selected files are compatible

#### Key Features

- **Asynchronous file loading**: Uses file_cache_service for efficient file operations
- **File size and line count**: Displays metadata about selected files
- **File previews**: Shows content previews when enabled
- **File validation**: Checks if selected files are valid for comparison

## Keyboard Navigation

LocalizerAppMain offers comprehensive keyboard navigation for accessibility and efficiency:

### Global Shortcuts
- **Tab**: Navigate between interactive elements
- **Shift+Tab**: Navigate backward between elements
- **Enter**: Activate selected button or control
- **Arrow Up/Down**: Navigate through results tabs

### File Comparison
- **Ctrl+O**: Open source file browser
- **Ctrl+Shift+O**: Open target file browser
- **Ctrl+Enter**: Compare files
- **Ctrl+T**: Translate missing keys

### Results Navigation
- **Ctrl+F**: Focus search field
- **Ctrl+C**: Copy results to clipboard
- **Ctrl+[1-9]**: Switch to tab number [1-9]

To enable or disable keyboard navigation, go to Settings > Accessibility > Keyboard Navigation.

## Accessibility Features

LocalizerAppMain is designed with accessibility in mind:

### High Contrast Mode
Enables high contrast colors for better visibility for users with visual impairments.
- Access through Settings > Accessibility > High Contrast Mode

### Large Text Mode
Increases text size throughout the application.
- Access through Settings > Accessibility > Large Text

### Text Size Scaling
Fine-tune the text size with the text scaling slider.
- Access through Settings > Accessibility > Text Size Scale

### Screen Reader Support
All UI elements have appropriate labels and tooltips for screen reader compatibility.

### Directory Statistics
The summary displays:
- Total number of files compared
- Total missing keys across all files
- Total obsolete keys across all files

## Themes & Customization

### Built-in Themes
- **System**: Uses your System theme
- **Light**: Standard light theme
- **Dark**: Standard dark theme
- **AMOLED Dark**: Pure black background for AMOLED displays


### Custom Themes
You can create custom themes by modifying:
- Main color: Primary application color
- Accent color: Highlight color for buttons and interactive elements
- Background color: Main content area background
- Text color: Primary text color

Access theme settings via Settings > General Settings > Visual Appearance.

## Roadmap and Future Development

This page outlines the planned features and improvements for future releases of LocalizerAppMain, subject to change.

### Short-Term Goals (Next 3 Months)

#### Enhanced Format Support
- [ ] Add support for Android String Resources XML format
- [ ] Add support for iOS Strings format
- [ ] Improve XLIFF support with namespace preservation

#### Performance Improvements
- [ ] Optimize memory usage for multi-megabyte files

#### UI Enhancements
- [ ] Implement in-place editing for translations
- [ ] Add context menu for common operations
- [ ] Improve visual diff highlighting
- [ ] Line number tracking

#### Testing and Stability
- [ ] Add end-to-end testing with real files
- [ ] Improve error reporting and diagnostics

### Medium-Term Goals (Next 6-9 Months)

#### Feature Additions
- [ ] Implement batch operations for multiple files
- [ ] Add support for directory comparison
- [ ] Add version history tracking for files

#### Localization Workflow
- [ ] Add comment support for translators
- [ ] Implement glossary and terminology management
- [ ] Add placeholder validation and consistency checking
- [ ] Create workflow status tracking for translations

### Long-Term Vision (1+ Years)

#### Advanced Features
- [ ] Implement AI-powered translation suggestions
- [ ] Add visual context capture for translators
- [ ] Create translation memory system
- [ ] Implement real-time collaboration

#### Integration Ecosystem
- [ ] Develop integrations with version control systems
- [ ] Add support for translation management systems
- [ ] Implement CI/CD pipeline integration

### Contributing to the Roadmap

I welcome community input on our roadmap priorities. If you have suggestions or would like to contribute to implementing any of these features:

1. Join the discussion in the [GitHub Issues](https://github.com/KhazP/LocalizerAppMain/issues)
2. Tag feature requests with the "enhancement" label

## Code Style

This project follows these style guidelines:

1. **PEP 8**: Follow Python style guide
2. **Type hints**: Use type annotations where applicable
3. **Docstrings**: Include docstrings for all functions, classes, and modules
4. **Imports**: Organize imports alphabetically within sections

## Testing

All contributions should include appropriate tests:

1. **Unit tests**: For individual components and functions
2. **Integration tests**: For interactions between components
3. **UI tests**: For user interface components

Run tests with:
```bash
pytest
```

### Writing Tests

When adding new features, write appropriate tests:

1. **Unit tests** for new parsers, services, or utility functions
2. **Component tests** for UI elements
3. **Integration tests** for flows combining multiple components
4. **Snapshot tests** for visual regression testing

### Continuous Integration

Tests run automatically on GitHub Actions:
- On every push to main branch
- On all pull requests
- Test failures block merges

### Snapshot Testing

Snapshot tests verify UI components render consistently:

1. The component is rendered into a dictionary representation
2. The rendered output is serialized to a JSON representation
3. This is compared to a stored snapshot file
4. Differences indicate UI changes that might be bugs

```python
def test_file_input_component_snapshot(self, test_page, snapshot_comparator):
    """Test file input component matches snapshot"""
    component = FileInputComponent(test_page, mock_app)
    component_dict = format_component(component.build())
    mismatch = snapshot_comparator.compare(component_dict, "file_input_component")
    assert not mismatch, f"Snapshot mismatch:\n{mismatch.diff}"
```

### Mock Objects

Tests use mock objects to isolate components:

```python
@pytest.fixture
def mock_app():
    """Create a mock app with all required attributes"""
    app = Mock()
    app.COLORS = {
        "text": {"primary": "#000000", "secondary": "#666666"},
        "bg": {"accent": "#007BFF", "input": "#FFFFFF"},
        "border": {"default": "#CCCCCC"},
        "changes": {"added": "#4CAF50", "removed": "#F44336"}
    }
    app.config = {"show_preview": False}
    app.update_compare_button = Mock()
    return app
```

## Review Process

Pull requests are reviewed by maintainers who will:

1. Verify code quality and test coverage
2. Provide feedback on implementation
3. Request changes if necessary
4. Approve and merge when ready

By contributing, you agree that your code will be licensed under the project's license.

## FAQ

### General Questions

#### What is LocalizerAppMain?
LocalizerAppMain is an open-source tool for comparing and analyzing localization files across different formats. It helps translation teams identify missing, extra, or modified strings between source and target language files.

#### What file formats are supported?
The application supports multiple formats including:
- JSON (.json)
- XML (.xml, .resx)
- CSV (.csv)
- YAML (.yaml, .yml)
- Properties (.properties)
- Lang Files (.lang)
- XLIFF (.xlf, .xliff)

#### Is LocalizerAppMain free to use?
Yes, LocalizerAppMain is completely free and open-source under the MIT license.

#### Does it work on my operating system?
LocalizerAppMain works on Windows. macOS, and Linux support should be possible since it's built with Python and Flet, I'll work on it if requested.

### Usage Questions

#### How do I compare two files?
1. Click "Browse" to select your source file (original language)
2. Click "Browse" to select your target file (translated language)
3. Click "Compare" to analyze differences
4. View the results showing added, missing, and modified strings

#### How do I interpret the comparison results?
- `+` (green) indicates strings present in the source but missing from the target
- `-` (red) indicates strings present in the target but missing from the source
- No prefix indicates strings present in both files with identical values
- `~` indicates strings present in both files but with different values

#### Can I compare files in different formats?
Yes, you can compare files in different formats (e.g., JSON to XML). The application will extract the key-value pairs regardless of format.

#### What are namespaces in the context of this application?
Namespaces refer to the hierarchical organization of translation keys. For example, in the key `common.buttons.save`, the namespace would be `common.buttons`.

#### How do I use the machine translation feature?
1. Go to Settings > Translation
2. Enable machine translation
3. Enter your Google Cloud API key
4. Select source and target languages
5. After pressing Compare Files, use the "Translate Missing" button

### Technical Questions

#### Why am I seeing parsing errors?
Parsing errors typically occur when:
- The file format doesn't match its extension
- The file is corrupted or malformatted
- The file uses an unsupported encoding

#### How do I report bugs or request features?
Please report bugs and feature requests on our [GitHub Issues page](https://github.com/KhazP/LocalizerAppMain/issues).

#### How can I contribute to the project?
See our [Contributing Guidelines](CONTRIBUTING.md) for information on how to contribute code, documentation, or translations.

#### What are the system requirements?
- Python 3.8 or higher
- 4GB RAM (recommended)
- ~100MB disk space for the application
- Additional space for localization files

#### Can I use this in my CI/CD pipeline?
Yes, the core comparison logic can be used in CI/CD pipelines. I'm working on a dedicated CLI interface to make this easier, though release date is TBA.

## Troubleshooting

### Machine translation isn't working
Ensure your API key is valid and you have quota available in your Google Cloud account. Check that you've selected the correct source and target languages.

### Missing strings aren't being shown
Check if you have filter settings enabled. Try disabling the "Ignore patterns" option in Settings > Comparison.

### The UI looks different from the screenshots
Your theme setting might be different. Try switching between light, dark, and system themes in Settings > General.

### The application is running slowly
- Try closing other applications to free up system resources
- Enable "Optimize for large files" in Settings > Performance
- Consider using smaller input files or filtering with ignore patterns

### File format isn't recognized
Check that your file has the correct extension matching its content. If needed, you can manually specify the format in Settings > File Format > Preferred Format.

## Command Line Interface

LocalizerAppMain also offers a command-line interface for automation and scripting:

```bash
# Basic comparison
python cli/compare_files.py path/to/source.json path/to/target.json

# With options
python cli/compare_files.py path/to/source.json path/to/target.json --ignore-case --ignore-whitespace --output results.txt

# Git comparison (compare current file to HEAD)
python cli/compare_files.py path/to/file.json working -C /path/to/repo
```

For full CLI documentation run: `python cli/compare_files.py --help`

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Community & Support
- **Questions**: Ask in [GitHub Discussions](https://github.com/KhazP/LocalizerAppMain/discussions)
- **Bug Reports**: Submit to [GitHub Issues](https://github.com/KhazP/LocalizerAppMain/issues)
- **Feature Requests**: Tag with "enhancement" in [GitHub Issues](https://github.com/KhazP/LocalizerAppMain/issues)