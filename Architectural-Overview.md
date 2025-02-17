Architecture Overview (as of v0.3.1)

The Localization Comparison Tool is a comprehensive application designed to facilitate the comparison and synchronization of localization files across different formats. This document provides a high-level overview of the codebase, detailing the primary components and their interactions.

High-Level Components

The system is divided into several key components:

GUI Layer (GUI directory):

Built using the Flet framework, this layer handles all user interactions.The main entry point is flet_gui.py, which sets up the application's interface and event handling.Components like FileInputComponent and ResultsViewComponent modularize the UI for handling file inputs and displaying comparison results, respectively.

Logic Layer (logic.py):

This module contains the core functionality for parsing different file formats and comparing their contents.It supports various formats like JSON, YAML, CSV, and traditional language files through specific parsers (JSONParser, YAMLParser, etc.).The comparison logic includes handling of different configurations such as ignoring case, whitespace, and managing placeholders.

Configuration Management (config.py):

Manages default settings and user preferences that affect how files are parsed and compared.Settings include options like ignore_case, auto_fill_missing, and theme preferences which are loaded and saved in a JSON format.

Theme Management (themes.py):

Defines different color schemes and styles for the application, allowing for dynamic theme switching based on user preferences.

Utility Scripts:

compare_files.py: A standalone script that can be used outside the GUI for comparing files directly from the command line.mixed_parser.py: Part of the MixedParser package, it handles files containing mixed content types.

Git Integration (get_file_content function in logic.py):

Provides functionality to fetch file contents from different commits or branches for comparison.

Translation and Internationalization:

machine_translate function in logic.py supports translating missing keys using an external API.

Error Handling and Logging:

Systematic error handling and logging mechanisms are in place, particularly within parsing functions to log issues like format errors or missing fields.

Architectural Invariants

Separation of Concerns: The GUI layer is strictly separated from the logic layer, ensuring that user interface concerns do not bleed into the core functionality.

Modularity: The system is built with distinct components for handling specific formats, making it easy to extend support for new file types without affecting existing functionality.

Configurability: Almost all operational parameters of the tool can be configured by the user, and these preferences are persisted across sessions.

Boundaries and Interfaces

GUI and Logic Layer: The boundary between the GUI and the logic layer is maintained through well-defined interfaces. For instance, the GUI layer calls functions from the logic layer but does not directly manipulate data structures used within the logic layer.

File System: All interactions with the file system are encapsulated within utility functions which handle file reading and writing, abstracting these details from the core logic.

