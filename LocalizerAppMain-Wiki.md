# LocalizerAppMain Wiki

Welcome to the LocalizerAppMain wiki! This guide is designed primarily for translators who want to streamline and simplify the localization process. LocalizerAppMain is a modern, open-source Localization Comparison Tool built with [[Flet](https://flet.dev/)](https://flet.dev) that makes it easy to identify added or removed translation strings across various file formats.

---

## Overview

**LocalizerAppMain** is a basic GUI application that compares localization files (such as CSV, LANG, XML, etc.) to quickly spot differences between translation files. By automating the detection of new or missing strings, it helps translation teams ensure consistency and accuracy throughout the localization process. Built with Python and Flet, the tool is both developer-friendly and accessible to translators.

**Key Benefits:**
- **Streamlined Comparisons:** Quickly identify added or removed translation strings.
- **Multi-Format Support:** Works with a wide range of file formats including CSV, XML, LANG, and more to come.
- **User-Friendly Interface:** An intuitive GUI built with Flet that simplifies file comparisons.
- **Open Source:** Licensed under the MIT License, allowing for easy customization and contribution.

---

## Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- **Git:** Download and install the latest version from [[git-scm.com](https://git-scm.com/)](https://git-scm.com).  
  _Note: Default settings during installation should suffice._
- **Python 3.8+ (Optional):** Required only if you plan on building the project from source.

### Installation

#### For Translators

1. **Download the Latest Release:**  
   Navigate to the [[Releases](https://github.com/KhazP/LocalizerAppMain/releases)](https://github.com/KhazP/LocalizerAppMain/releases) page and download the latest version of the Localization Comparison Tool.
2. **Run the Application:**  
   Simply launch the downloaded executable to start comparing your localization files.

#### For Developers

1. **Clone the Repository:**  
   ```bash
   git clone https://github.com/KhazP/LocalizerAppMain.git
   ```
2. **Install Dependencies:**  
   Navigate into the project folder and run:
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the Application:**  
   Execute the project using Python to launch the Flet-based GUI.

---

## Features

- **File Comparison:**  
  Compares localization files with a single click to detect added or removed strings.
  
- **Multi-Format Support:**  
  Handles CSV, XML, LANG, and other common localization file formats.
  
- **User-Friendly Interface:**  
  A modern GUI built with Flet that is intuitive and easy to navigate.
  
- **Developer-Ready:**  
  Easily customizable code for those looking to extend or integrate the tool further.

---

## How to Use the Tool

1. **Launch the Application:**  
   Open the tool using the downloaded release (or run via Python for developers).

2. **Load Localization Files:**  
   Use the interface to import your localization files.

3. **Compare Files:**  
   Once loaded, the application will analyze the files and highlight any added or removed translation strings.

4. **Review the Results:**  
   Use the clear visual cues provided by the tool to make any necessary updates to your translation files.

---

## FAQ

**Q: What file formats are supported?**  
A: The tool currently supports CSV, XML, LANG, YAML and TXT files, more to come.

**Q: Who is the target audience for LocalizerAppMain?**  
A: The tool is built with translators and localizers in mind.

**Q: Do I need to install Git to use the tool?**  
A: Yes, Git is necessary for the app to run, I still haven't found a way around it.

**Q: Where can I report issues or request features?**  
A: Issues, suggestions, and feature requests can be submitted via the [[GitHub Issues](https://github.com/KhazP/LocalizerAppMain/issues)](https://github.com/KhazP/LocalizerAppMain/issues) page.

---

## Troubleshooting

- **Issue: Application Won’t Launch**  
  _Solution:_ Ensure you have the correct version of Python installed (if building from source), if not, ensure that you have Gut installed, and that all dependencies from the `requirements.txt` file have been installed.

- **Issue: File Format Not Recognized**  
  _Solution:_ Verify that your localization files follow a supported format. If you encounter persistent issues, consider opening an issue on GitHub with details about your file format.

- **General Troubleshooting:**  
  Check the [[README](https://github.com/KhazP/LocalizerAppMain/blob/main/README.md)](https://github.com/KhazP/LocalizerAppMain/blob/main/README.md) and project documentation [WIP] for additional guidance, or search for similar issues on the GitHub repository.

---

## Contribution Guidelines

Even if you’re primarily a translator, your input is invaluable. Here’s how you can contribute:

- **Feedback and Issue Reporting:**  
  Use the [[GitHub Issues](https://github.com/KhazP/LocalizerAppMain/issues)](https://github.com/KhazP/LocalizerAppMain/issues) page to report bugs, provide feedback, or suggest new features.

- **Translation Enhancements:**  
  If you notice inconsistencies or errors in the localization output, please document these findings and consider contributing fixes or improved translation guidelines.

- **Testing and Reviews:**  
  Try out new releases and share your experiences. Your practical insights can help improve the tool for everyone.

For developers interested in code contributions, please review the repository’s contribution guidelines and submit pull requests for review.

---

## License

LocalizerAppMain is licensed under the [[MIT License](https://github.com/KhazP/LocalizerAppMain/blob/main/LICENSE)](https://github.com/KhazP/LocalizerAppMain/blob/main/LICENSE). This open-source license allows you to use, modify, and distribute the software with minimal restrictions.

---

## Additional Resources

- **Flet Documentation:**  
  Learn more about Flet and how it powers the user interface at [[flet.dev](https://flet.dev/)](https://flet.dev).

- **Git Documentation:**  
  For more information on Git and version control, visit [[git-scm.com](https://git-scm.com/)](https://git-scm.com).

- **Project Releases:**  
  Stay updated with the latest releases and changes on the [[Releases](https://github.com/KhazP/LocalizerAppMain/releases)](https://github.com/KhazP/LocalizerAppMain/releases) page.

---

## Contact & Support

For further questions or support, please:
- Open an issue on the [[GitHub repository](https://github.com/KhazP/LocalizerAppMain/issues)](https://github.com/KhazP/LocalizerAppMain/issues).
- Reach out via the project's contact methods as listed in the repository.
