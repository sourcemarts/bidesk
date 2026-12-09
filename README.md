# bidesk

**bidesk** is a desktop business-intelligence app for Windows. Connect your databases or import files, explore data with SQL, build charts and interactive dashboards, and present them as slide decks. Everything runs on your computer: your data stays on your device, in an encrypted local warehouse.

> This repository only hosts **release files** (Windows installers and update metadata). The source code is not published here.

![bidesk chart builder with the notebook playground](gallery/chart-builder3.png)

## Download

Get the latest version from **[Releases](https://github.com/sourcemarts/bidesk/releases/latest)**:

- `bidesk_<version>_x64-setup.exe`: standard installer (recommended)
- `bidesk_<version>_x64_en-US.msi`: MSI package for managed deployments

Requirements: Windows 10 or 11 (64-bit) with Microsoft Edge WebView2 (installed automatically when missing). The installer is not Authenticode-signed yet, so Windows SmartScreen may warn you: choose **More info → Run anyway** after checking that the file came from this page. Installed apps update themselves from this repository; every update is verified with bidesk's signing key before it is installed.

## What you can do

- **Connect data**: PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, MongoDB, Redis, Snowflake, SQLite/DuckDB files and many cloud presets (read-only); import CSV/Excel into an encrypted local warehouse; browse and import Kaggle datasets.
- **Query with SQL Lab**: CodeMirror editor with autocomplete, run selection, formatting, history, saved queries and exports.
- **Build charts**: Superset-style chart builder with saved, simple and custom SQL metrics, multiple dimensions, time ranges and 190+ ECharts templates, plus custom GeoJSON maps.
- **Design dashboards**: drag-and-drop layout, native filters, cross-filtering, markdown and export/import.
- **Present**: 16:9 slide studio with live charts, transitions and presentation mode; export to PDF, PPTX or PNG.
- **Analyse in notebooks**: local Python (Pyodide) and R (webR) notebooks with SQL cells, sending results straight to the chart builder.
- **Bilingual UI**: English and Indonesian, light and dark themes.

## Subscription

bidesk includes a free trial. Subscriptions can be paid in the app with **PayPal** (USD, international) or **QRIS / Virtual Account** (IDR, Indonesia).

## Gallery

| | |
| --- | --- |
| ![Chart builder](gallery/chart-builder3.png)<br>Chart builder | ![Chart builder: Customize](gallery/chart-builder2.png)<br>Chart builder: Customize |
| ![Chart builder with notebook](gallery/chart-builder.png)<br>Chart builder next to the notebook | ![Chart from notebook data](gallery/chat-builder-from-data-notebook.png)<br>Chart from notebook data |
| ![Dashboard](gallery/dashboard3.png)<br>Dashboard | ![Dashboard view](gallery/dashboard2.png)<br>Dashboard with filters |
| ![Dashboard editor](gallery/dashboard-builder.png)<br>Dashboard editor | ![Editing a dashboard](gallery/edit-dashboard.png)<br>Editing a dashboard |
| ![Home](gallery/dashboard.png)<br>Home overview | ![SQL Lab](gallery/sql-lab.png)<br>SQL Lab |
| ![Data sources](gallery/datasource2.png)<br>Data sources | ![Data sources (Indonesian)](gallery/dataspurce.png)<br>Data sources (Indonesian UI) |
| ![Kaggle integration](gallery/datasource3.png)<br>Kaggle integration | ![Kaggle datasets](gallery/data-source-kaggle.png)<br>Kaggle datasets (Indonesian UI) |
| ![Datasets](gallery/dataset2.png)<br>Datasets | ![Datasets (Indonesian)](gallery/dataset.png)<br>Datasets (Indonesian UI) |
| ![Chart templates](gallery/gallery-chats4.png)<br>Chart templates | ![Template preview](gallery/gallery-chats5.png)<br>Template preview |
| ![Template gallery](gallery/gallery-chats2.png)<br>Template gallery (Indonesian UI) | ![Template gallery with notebook](gallery/gallery-chats.png)<br>Templates next to the notebook |
| ![Template preview (Indonesian)](gallery/gallery-chats3.png)<br>Template preview (Indonesian UI) | ![Presentation decks](gallery/slide-present.png)<br>Presentation decks |
| ![Slide studio](gallery/slide-present-editor.png)<br>Slide studio | ![Slide transitions](gallery/slide-present-editor2.png)<br>Slide transitions |
| ![Presentation mode](gallery/slide-present-play.png)<br>Presentation mode | |

## Documentation

The user guide (English and Indonesian) lives in **[sourcemarts/bidesk-docs](https://github.com/sourcemarts/bidesk-docs)**.
