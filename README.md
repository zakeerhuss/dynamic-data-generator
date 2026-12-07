# Dynamic Synthetic Data Generator

> **Build custom datasets on the fly, invent your own data patterns, inject real-world messiness (nulls & duplicates), and export CSVs directly in your browser—zero backend, zero cost, 100% offline-capable.**

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Zero Backend](https://img.shields.io/badge/Backend-None%20(100%25%20Client--Side)-brightgreen)
![Challenge](https://img.shields.io/badge/51--Week%20Build-Week%201%20of%2051-orange)

**Live Demo:** [https://zakeerhuss.github.io/dynamic-data-generator/](https://zakeerhuss.github.io/dynamic-data-generator/)

![App Preview](screenshot.png)

---

## Why This Exists
Practicing SQL, Python, or data engineering on spotless Kaggle CSVs doesn't prepare you for real-world operational data. Actual ERP and logistics exports are full of duplicate IDs, missing timestamps, and blank fields.

This tool lets analysts, data engineers, and learners design **any custom schema** block-by-block, dial in exact error rates, and download realistic messy CSV files in seconds—without installing Python or uploading anything to a server.

---

## Key Features
* **Dynamic Schema Builder:** Click `+ Add Column` to add as many columns as you need, with built-in hover `(i)` tooltips and auto-updating format hints.
* **Custom Pattern Creator:** Invent your own data types directly from the web UI using `#` (random digit) and `A` (random capital letter)—e.g., `AP-##-AA-####` for vehicle numbers or `5#####` for pincodes.
* **Real-World Messiness Injection:** Configure per-column `Null %` rates and global `Duplicate Rows (%)` to simulate dirty production exports.
* **Live 5-Row Preview:** Instantly inspect your schema and highlighted `(null)` values before generating the full dataset.
* **100% Client-Side CSV Export:** Uses the browser's native `Blob` API to generate and download up to 100,000 rows locally—works completely offline.

---

## Supported Column Types

| Category | Values / Format | Example Output |
| :--- | :--- | :--- |
| **Serial ID** | Prefix string (e.g., `AWB1000`) | `AWB10001`, `AWB10002`, `AWB10003` |
| **Categories** | Comma-separated list (e.g., `BLR, HYD, MAA`) | `HYD`, `BLR`, `MAA` |
| **Random Number** | Min-Max range (e.g., `1-50`) | `14.8`, `42.1`, `6.3` |
| **Date & Timestamp** | Last `N` days (e.g., `30`) | `2026-11-28 09:15:42` |
| **True / False (Boolean)** | No input needed | `True`, `False` |
| **Custom Pattern** | `#` = digit, `A` = letter (e.g., `KA-##-AA-####`) | `KA-04-MX-8291` |

---

## How to Use

### Option 1: Use Online (No Setup)
Open the live web app directly in your browser:  
**[https://zakeerhuss.github.io/dynamic-data-generator/](https://zakeerhuss.github.io/dynamic-data-generator/)**

### Option 2: Clone & Run Offline
```bash
git clone [https://github.com/zakeerhuss/dynamic-data-generator.git](https://github.com/zakeerhuss/dynamic-data-generator.git)
cd dynamic-data-generator