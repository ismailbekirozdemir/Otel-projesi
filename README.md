# Otel Projesi — Desktop Hotel Automation (Python & PyQt6)

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyQt6](https://img.shields.io/badge/GUI-PyQt6-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

> **Desktop Hotel Management & Reservation System** built with **Python**, **PyQt6**, and **SQLite**. Designed with Qt Designer `.ui` forms and dynamic path resolution (`sys._MEIPASS`) for seamless execution both from source and as a standalone PyInstaller `.exe`.

---

## Project Evolution

This repository is the initial desktop prototype of my Hotel Automation project, which later evolved across languages and architectures:

- **v1 (Python / PyQt6 / SQLite):** **Otel-projesi** *(this repository)*
- **v2 (Java 17 / JavaFX 21 / SQLite):** [Otej-java](https://github.com/ismailbekirozdemir/Otej-java)
- **v3 (Rust / Axum / SQLx / MySQL):** [Yazilim-insasi](https://github.com/ismailbekirozdemir/Yazilim-insasi)

---

## Features

- **Interactive Room Dashboard (`UI/arayuz.ui`):** Visual room selection and status overview.
- **Reservation Modal (`UI/rezervasyon.ui`):** Capture guest identity (`ad`, `soyad`, `tc_kimlik`, `telefon`), check-in/check-out dates, and room bookings.
- **Relational SQLite Persistence (`database/database.py`):** Foreign-key enforced schema (`PRAGMA foreign_keys = ON`) with `odalar`, `musteri`, and `rezervasyon` tables.
- **PyInstaller-Ready Resource & DB Resolution:** Automatically switches between local project paths and bundled `sys._MEIPASS` / executable directories when packaged as a `.exe`.

---

## Project Structure

```text
├── UI/
│   ├── arayuz.ui             # Main hotel dashboard Qt Designer layout
│   ├── arayuz_ui.py          # Compiled UI module
│   ├── rezervasyon.ui        # Room reservation dialog layout
│   └── rezervasyon_ui.py     # Compiled reservation dialog module
├── database/
│   ├── __init__.py
│   └── database.py           # SQLite schema initialization & CRUD helpers (Otel.db)
└── main/
    ├── main.py               # PyQt6 application entry point & UI event handlers
    ├── oda_ekleme.py         # Room seeding / management helper script
    └── test_database.py      # Database verification test script
```

---

## Getting Started

```bash
# 1. Install PyQt6
pip install PyQt6

# 2. Run the desktop application
python main/main.py
```

To run the database check script:

```bash
python main/test_database.py
```

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
