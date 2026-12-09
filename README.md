# bidesk

**bidesk** is a desktop business-intelligence app for Windows. Connect your databases or import files, explore data with SQL, build charts and interactive dashboards, and present them as slide decks. Everything runs on your computer: your data stays on your device, in an encrypted local warehouse.

> This repository only hosts **release files** (Windows installers and update metadata). The source code is not published here.

![bidesk home](assets/home.png)

## Download

Get the latest version from **[Releases](https://github.com/sourcemarts/bidesk/releases/latest)**:

- `bidesk_<version>_x64-setup.exe`: standard installer (recommended)
- `bidesk_<version>_x64_en-US.msi`: MSI package for managed deployments

Requirements: Windows 10 or 11 (64-bit) with Microsoft Edge WebView2 (installed automatically when missing). The installer is not Authenticode-signed yet, so Windows SmartScreen may warn you: choose **More info → Run anyway** after checking that the file came from this page. Installed apps update themselves from this repository; every update is verified with bidesk's signing key before it is installed.

## Highlights

| | |
| --- | --- |
| **Data sources**: PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, MongoDB, Redis, Snowflake, SQLite/DuckDB files and many cloud presets; CSV/Excel import; Kaggle datasets. | ![Data sources](assets/data-sources.png) |
| **SQL Lab**: CodeMirror editor with autocomplete, run selection, formatting, history and saved queries; read-only by design. | ![SQL Lab](assets/sql-lab.png) |
| **Chart builder**: Superset-style controls, saved / simple / custom SQL metrics, multiple dimensions, 190+ ECharts templates and custom GeoJSON maps. | ![Chart builder](assets/explore.png) |
| **Dashboards**: drag-and-drop layout, native filters, cross-filtering, markdown, export/import. | ![Dashboard](assets/dashboard-editor.png) |
| **Presentations**: 16:9 slide studio with live charts; export to PDF, PPTX or PNG. | ![Presentations](assets/slides-studio.png) |
| **Notebook playground**: local Python (Pyodide) and R (webR) notebooks with SQL cells and Kaggle inputs. | ![Notebook](assets/notebook-list.png) |

## Subscription

bidesk includes a free trial. Subscriptions can be paid with **PayPal** (USD, international) or **QRIS / Virtual Account** (IDR, Indonesia) directly from the app.

## Documentation

The user guide (English and Indonesian) lives in **[sourcemarts/bidesk-docs](https://github.com/sourcemarts/bidesk-docs)**.
