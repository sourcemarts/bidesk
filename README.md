# bidesk

## Bahasa Indonesia

**bidesk** adalah aplikasi business intelligence (BI) desktop untuk Windows (macOS masih dalam tahap preview). Hubungkan database atau impor file, analisis data dengan SQL, buat chart dan dashboard interaktif, lalu susun presentasi. Data diproses di komputer Anda dan disimpan dalam penyimpanan lokal terenkripsi.

- **Sumber data:** PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, MongoDB, Redis, Snowflake, SQLite/DuckDB, CSV, Excel, dan lainnya.
- **Analisis dan visualisasi:** SQL Lab, chart builder dengan 190+ template, dashboard interaktif, serta notebook Python dan R.
- **Presentasi:** susun slide dengan chart bidesk dan ekspor ke PDF, PPTX, atau PNG.
- **Bahasa:** antarmuka tersedia dalam Bahasa Indonesia dan English.

**[Unduh versi terbaru](https://github.com/sourcemarts/bidesk/releases/latest)** | **[Baca panduan](https://github.com/sourcemarts/bidesk-docs)**

Repo ini hanya menyediakan installer, metadata pembaruan, ketentuan penggunaan, dan kebijakan keamanan. bidesk adalah perangkat lunak proprietary, bukan open source; lihat [LICENSE.md](LICENSE.md). Versi macOS untuk Apple Silicon masih berupa preview.

## English

**bidesk** is a desktop business-intelligence app for Windows (macOS preview). Connect your databases or import files, explore data with SQL, build charts and interactive dashboards, and present them as slide decks. Everything runs on your computer: your data stays on your device, in an encrypted local warehouse.

> This repository only hosts **release files** (installers and update metadata), the terms of use and the security policy. The source code is not published here, and bidesk is not open-source software: see [LICENSE.md](LICENSE.md).

![bidesk chart builder with the notebook playground](gallery/chart-builder3.png)

## Download

Get the latest version from **[Releases](https://github.com/sourcemarts/bidesk/releases/latest)**:

| Your computer | File | Notes |
| --- | --- | --- |
| Windows 10/11 (64-bit) | `bidesk_<version>_x64-setup.exe` | **Recommended.** Standard installer, updates itself. |
| Windows, managed by IT | `bidesk_<version>_x64_en-US.msi` | MSI package for deployment tools (Intune, GPO). |
| Mac with Apple Silicon (M1 or newer) | `bidesk_<version>_aarch64.dmg` | **Preview**, see below. |

The `.sig` files and `latest.json` are used by the built-in updater; you do not need to download them.

Requirements: Windows 10 or 11 (64-bit) with Microsoft Edge WebView2 (installed automatically when missing). The installer is not Authenticode-signed yet, so Windows SmartScreen may warn you: choose **More info → Run anyway** after checking that the file came from this page. Installed apps update themselves from this repository; every update is verified with bidesk's signing key before it is installed.

**macOS (preview).** The Apple Silicon build is an early preview and is less tested than the Windows version. It is not yet included in automatic updates: download new versions from Releases by hand. If macOS refuses to open the app, right-click it in Applications, choose **Open** and confirm. Intel Macs are not supported yet.

## What you can do

- **Connect data**: PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, MongoDB, Redis, Snowflake, SQLite/DuckDB files and many cloud presets (read-only); import CSV/Excel into an encrypted local warehouse; browse and import Kaggle datasets.
- **Query with SQL Lab**: CodeMirror editor with autocomplete, run selection, formatting, history, saved queries and exports.
- **Build charts**: chart builder with saved, simple and custom SQL metrics, multiple dimensions, time ranges and 190+ ECharts templates, plus custom GeoJSON maps.
- **Design dashboards**: drag-and-drop layout, native filters, cross-filtering, markdown and export/import.
- **Present**: 16:9 slide studio with live charts, transitions and presentation mode; export to PDF, PPTX or PNG.
- **Analyse in notebooks**: local Python (Pyodide) and R (webR) notebooks with SQL cells, sending results straight to the chart builder.
- **Bilingual UI**: English and Indonesian, light and dark themes.

## Subscription

bidesk includes a free trial. Subscriptions can be paid in the app with **PayPal** (USD, international) or **QRIS / Virtual Account** (IDR, Indonesia).

## Gallery

| | |
| --- | --- |
| ![Chart builder](gallery/chart-builder3.png)<br>**Chart builder**<br>Pick a dataset, choose one of 30+ visualisation types, set metrics and dimensions, and preview the chart next to the Python notebook that produced the data. | ![Chart builder: Customize](gallery/chart-builder2.png)<br>**Chart builder: Customize**<br>Fine-tune titles, colour scheme, number format, legend, labels and chart-specific options such as donut radius, slice gap or rose mode. |
| ![Chart builder next to the notebook](gallery/chart-builder.png)<br>**Chart builder next to the notebook**<br>The same pie chart built in the chart builder and in matplotlib, side by side with the notebook cells (Indonesian UI). | ![Chart from notebook data](gallery/chat-builder-from-data-notebook.png)<br>**Chart from notebook data**<br>A DataFrame from the notebook opened in the chart builder with one click (Open in Chart builder) and turned into an interactive ECharts chart. |
| ![Dashboard](gallery/dashboard3.png)<br>**Dashboard**<br>A finished dashboard with native filters (country, invoice date), pie, bar and ranking charts and a sortable table with in-cell bars. | ![Dashboard with filters](gallery/dashboard2.png)<br>**Dashboard with filters**<br>Dashboard in view mode with hover tooltips, cross-filter controls, auto refresh and an Apply button for filter changes (Indonesian UI). |
| ![Dashboard editor](gallery/dashboard-builder.png)<br>**Dashboard editor**<br>Edit mode: a 12-column grid with row and column controls, resize handles, tabs, and a palette of saved charts, elements and templates to add. | ![Editing a dashboard](gallery/edit-dashboard.png)<br>**Editing a dashboard**<br>Arrange widgets by drag and drop or with keyboard-friendly arrow buttons, set widths per widget and lock items in place (Indonesian UI). |
| ![Home overview](gallery/dashboard.png)<br>**Home overview**<br>The home page counts your charts, dashboards, datasets and triggered alerts, and lists favourites and recently changed assets (Indonesian UI). | ![SQL Lab](gallery/sql-lab.png)<br>**SQL Lab**<br>Write SQL with autocomplete and formatting, browse warehouse tables and columns, run queries and filter, sort or export the results. |
| ![Data sources](gallery/datasource2.png)<br>**Data sources**<br>Read-only database connections and tables imported into the encrypted local warehouse, with an instant preview of the selected table. | ![Data sources (Indonesian UI)](gallery/dataspurce.png)<br>**Data sources (Indonesian UI)**<br>The same data sources page in Indonesian: connections, local tables and a table preview. |
| ![Kaggle integration](gallery/datasource3.png)<br>**Kaggle integration**<br>Search Kaggle datasets, competitions, models and notebooks, inspect files, then import them into the warehouse or copy them into a notebook project. | ![Kaggle datasets (Indonesian UI)](gallery/data-source-kaggle.png)<br>**Kaggle datasets (Indonesian UI)**<br>Dataset details from Kaggle (owner, licence, size, votes, downloads, usability) with its file list and import options. |
| ![Datasets](gallery/dataset2.png)<br>**Datasets**<br>Register tables or virtual SQL queries as datasets with their own column labels, calculated columns and metrics, then create charts from them. | ![Datasets (Indonesian UI)](gallery/dataset.png)<br>**Datasets (Indonesian UI)**<br>The datasets list in Indonesian, with favourites, tags and quick Create chart, Edit and Delete actions. |
| ![Chart templates](gallery/gallery-chats4.png)<br>**Chart templates**<br>A gallery of 190+ ECharts templates grouped by category, each with a live preview on sample data and a Use button that connects it to your dataset. | ![Template preview](gallery/gallery-chats5.png)<br>**Template preview**<br>Preview a template, see what data it needs and which catalogue entries it covers, and switch to related variants before using it. |
| ![Template gallery (Indonesian UI)](gallery/gallery-chats2.png)<br>**Template gallery (Indonesian UI)**<br>The template gallery in Indonesian with search, status and classification filters. | ![Templates next to the notebook](gallery/gallery-chats.png)<br>**Templates next to the notebook**<br>Browse templates while the Python notebook stays open in the right panel, ready to send its data to a template. |
| ![Template preview (Indonesian UI)](gallery/gallery-chats3.png)<br>**Template preview (Indonesian UI)**<br>The template preview dialog in Indonesian, showing data requirements, tags and other variants in the category. | ![Presentation decks](gallery/slide-present.png)<br>**Presentation decks**<br>Manage slide decks: open, rename, duplicate, delete, import from JSON or start a new deck. |
| ![Slide studio](gallery/slide-present-editor.png)<br>**Slide studio**<br>Design 16:9 slides with text, shapes, images, tables and live bidesk charts, with a slide list and properties panel. | ![Slide transitions](gallery/slide-present-editor2.png)<br>**Slide transitions**<br>Format text and choose from 20 slide transitions (fade, slide, zoom, 3D, wipe) with a live preview. |
| ![Presentation mode](gallery/slide-present-play.png)<br>**Presentation mode**<br>Present full screen with live charts and a toolbar for laser pointer, speaker notes, pen, highlighter and looping. |  |

## Licence and security

- bidesk is proprietary software; using it means you accept the **[Terms of Use](LICENSE.md)**.
- Found a security problem? Please report it privately as described in **[SECURITY.md](SECURITY.md)**, not in a public issue.

## Documentation

The user guide (English and Indonesian) lives in **[sourcemarts/bidesk-docs](https://github.com/sourcemarts/bidesk-docs)**.
