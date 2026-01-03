# Developer Guide

This document contains technical details about the architecture, database schema, and build process of LocalizerAppMain.

## 🏗️ Architecture

The application follows a **Clean Architecture** approach with the **BLoC (Business Logic Component)** pattern for state management.

### Directory Structure
*   `lib/business_logic/`: Contains BLoCs (State management).
*   `lib/data/`: Data providers, repositories, and models.
*   `lib/presentation/`: UI Setup (Views, Widgets, Themes).
*   `lib/core/`: Shared services (FileService, TranslationService).

## 💾 Database Schema (Hive)

The app uses **Hive** (NoSQL key-value database) for local persistence.

### `ComparisonSession`
Box Name: `comparison_history_box`
Stores formatted history of past comparisons.

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | String | UUID v4 |
| `timestamp` | DateTime | Execution time |
| `file1Path` | String | Source file path |
| `file2Path` | String | Target file path |
| `stringsAdded` | int | Count of added keys |
| `stringsRemoved` | int | Count of removed keys |
| `stringsModified` | int | Count of modified values |

### `AppSettings`
Box Name: `app_settings_box`
Persists user preferences.

| Field | Hive Index | Description |
| :--- | :--- | :--- |
| `defaultSourceFormat` | 0 | Preferred source extension |
| `defaultTargetFormat` | 1 | Preferred target extension |
| `ignorePatterns` | 2 | List of Regex strings to ignore |
| `appThemeMode` | 7 | `Light`, `Dark`, or `Amoled` |
| `accentColorValue` | 8 | Main UI color (int) |
| `geminiApiKey` | 20 | Encrypted API Key for AI service |

## 🧪 Testing

We use the standard `flutter_test` package.
*   **Unit Tests**: Located in `test/business_logic` and `test/core`.
*   **Widget Tests**: Located in `test/presentation`.

Run all tests:
```bash
flutter test
```

## 📦 Build Instructions

### Prerequisites
*   Flutter SDK 3.19+
*   Windows 10/11 SDk (for Windows build)

### Steps
1.  **Get Dependencies**:
    ```bash
    flutter pub get
    ```
2.  **Generate Code** (Hive Adapters, Freezed models):
    ```bash
    dart run build_runner build --delete-conflicting-outputs
    ```
3.  **Run**:
    ```bash
    flutter run -d windows
    ```
