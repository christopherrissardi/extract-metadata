<div align="center">

# 🔎 Extract Metadata

**Automated OSINT Bash script for discovering public documents on a target domain and extracting their embedded metadata.**

[![Language: Bash](https://img.shields.io/badge/Language-Bash-121011?style=for-the-badge&logo=gnu-bash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Platform: Debian / Ubuntu](https://img.shields.io/badge/Platform-Debian%20%2F%20Ubuntu-A81D33?style=for-the-badge&logo=debian&logoColor=white)](https://www.debian.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

[Overview](#-overview) • [Features](#-features) • [Prerequisites](#-prerequisites) • [Usage](#-usage) • [License](#-license)

</div>

---

> [!IMPORTANT]
> **Educational & Authorized OSINT Only:** This script is designed for defensive auditing, footprinting awareness, and authorized security assessments. Always respect target scope and search engine terms of service.

---

## 📖 Overview

**Extract Metadata** (`extract_metadata.sh`) automates the process of locating publicly indexed files (such as `PDF`, `DOC`, `DOCX`, `XLS`, `XLSX`, `PPT`, `PPTX`, and `RAW`) on a specified domain using search-engine dorking via `lynx`, downloading the discovered files with `wget`, and inspecting their internal metadata (authors, software versions, creation dates, and system paths).

---

## ✨ Features

| Feature | Description |
| :--- | :--- |
| **🌐 Domain Document Discovery** | Queries `site:<domain> filetype:<ext>` via `lynx --dump` to locate indexed public files |
| **📥 Automated Retrieval** | Extracts matching document URLs and downloads them quietly using `wget` |
| **🧬 Metadata Inspection** | Analyzes downloaded documents to reveal embedded author, software, and timestamp metadata |
| **📦 Auto-Dependency Check** | Ensures `lynx` and package lists are updated on Debian/Ubuntu systems |

---

## 📂 Project Structure

```text
extract-metadata/
├── extract_metadata.sh    # Main OSINT document discovery and metadata extraction script
├── LICENSE                # MIT License
└── README.md              # Project documentation
```

---

## 🛠️ Prerequisites

- **Debian / Ubuntu / Kali Linux** (`apt` package manager)
- **lynx** (installed automatically by the script if missing)
- **wget** & **exiftool** (recommended for full metadata parsing)
- Active internet connection

---

## 🚀 Usage

### 1. Clone the repository
```bash
git clone https://github.com/christopherrissardi/extract-metadata.git
cd extract-metadata
```

### 2. Grant execution permission
```bash
chmod +x extract_metadata.sh
```

### 3. Run with target domain and file extension
```bash
./extract_metadata.sh example.com pdf
```

> [!TIP]
> Running `./extract_metadata.sh` without arguments displays the built-in banner, supported file formats, and usage instructions.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

<div align="center">

Made with ☕ by [**Christopher Rissardi**](https://github.com/christopherrissardi)

</div>