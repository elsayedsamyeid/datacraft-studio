<div align="center">

<img src="assets/brand-mark.svg" width="104" height="104" alt="DataCraft Studio">

# DataCraft Studio

### One workspace for every data source you use.

Explore, query and understand databases, document stores, search engines, vector stores and local files<br>
in one fast, native Windows app. Your data never leaves your machine.

<br>

<a href="https://apps.microsoft.com/detail/9P2M2SM4WMRQ"><img src="https://img.shields.io/badge/Get%20it%20from%20Microsoft%20Store-2563eb?style=for-the-badge&logo=windows&logoColor=white" alt="Get it from Microsoft Store" height="44"></a>

<sub>No security prompt, and the Store keeps it up to date. No Store on your PC? <a href="https://github.com/elsayedsamyeid/datacraft-studio/releases/latest/download/DataCraft-Studio-x64-setup.exe">Download the installer</a>.</sub>

<sub>Windows 10 / 11 · 64-bit · Free forever · Free account · <a href="https://github.com/elsayedsamyeid/datacraft-studio/releases/latest">Release notes</a></sub>

<br><br>

[![Latest release](https://img.shields.io/github/v/release/elsayedsamyeid/datacraft-studio?style=flat-square&label=latest&color=0f172a)](https://github.com/elsayedsamyeid/datacraft-studio/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/elsayedsamyeid/datacraft-studio/total?style=flat-square&color=0f172a)](https://github.com/elsayedsamyeid/datacraft-studio/releases)
![No telemetry](https://img.shields.io/badge/telemetry-none-16a34a?style=flat-square)
![Data sources](https://img.shields.io/badge/data%20sources-12-7c3aed?style=flat-square)

<br>

<img src="assets/social-card.png" alt="DataCraft Studio Free and Pro workspaces" width="100%">

</div>

<br>

## ✨ Highlights

<table>
<tr>
<td width="50%" valign="top">

### 🔌 Every source, one app
PostgreSQL, SQL Server, MySQL, SQLite, DuckDB, MongoDB, Elasticsearch, Qdrant, CSV, Excel, JSON and Parquet, all through the same connection flow.

</td>
<td width="50%" valign="top">

### 🧠 Autocomplete that knows your engine
Suggestions come from your live schema: real column types, aliases, procedures, MongoDB fields and Elasticsearch clauses.

</td>
</tr>
<tr>
<td valign="top">

### 📊 One grid for every shape of data
Rows, documents and search hits land in the same grid, with typed headers, search, aggregates and a JSON viewer.

</td>
<td valign="top">

### ⚡ Native and fast
A Rust core in a native window. It starts in a moment and needs no Java runtime.

</td>
</tr>
<tr>
<td valign="top">

### 🔒 Private by design
No telemetry. Database passwords stay in Windows Credential Manager.

</td>
<td valign="top">

### 📤 Export anything
CSV and Excel, copy as CSV, TSV, JSON or Markdown, and stream very large results straight to disk.

</td>
</tr>
</table>

## 🖼️ See it in action

**Autocomplete for every engine:** T-SQL, PostgreSQL, MongoDB pipelines and Elasticsearch Query DSL.

<img src="assets/autocomplete-providers.png" alt="Autocomplete for SQL Server, PostgreSQL, MongoDB and Elasticsearch" width="100%">

**Nested data, opened in one click.**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/json-viewer-dark.png">
  <img src="assets/screenshots/json-viewer-light.png" alt="A nested MongoDB document in the JSON viewer" width="100%">
</picture>

**Every source in one connection picker, with history across all of them.**

<img src="assets/providers-history.png" alt="The connection picker and cross-source query history" width="100%">

<details>
<summary><b>More screenshots</b></summary>
<br>

**PostgreSQL results**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/hero-results-dark.png">
  <img src="assets/screenshots/hero-results-light.png" alt="PostgreSQL results with typed headers" width="100%">
</picture>

**Elasticsearch hits**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/results-elasticsearch-dark.png">
  <img src="assets/screenshots/results-elasticsearch-light.png" alt="Elasticsearch hits in the result grid" width="100%">
</picture>

**A folder of CSV files, queried like a database**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/results-csv-dark.png">
  <img src="assets/screenshots/results-csv-light.png" alt="CSV file contents in the result grid" width="100%">
</picture>

</details>

## 🗄️ Supported data sources

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge)
![MySQL / MariaDB](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-00758F?style=for-the-badge&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-0F80CC?style=for-the-badge&logo=sqlite&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFC700?style=for-the-badge&logo=duckdb&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-00A35C?style=for-the-badge&logo=mongodb&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge)
![CSV](https://img.shields.io/badge/CSV-16A34A?style=for-the-badge)
![Excel](https://img.shields.io/badge/Excel-15803D?style=for-the-badge)
![JSON](https://img.shields.io/badge/JSON-334155?style=for-the-badge)
![Parquet](https://img.shields.io/badge/Parquet-7C3AED?style=for-the-badge)

## 💎 Free and Pro

One app for everyone. Free has no time limit and needs a free account. When that account has Pro, Pro unlocks in the same app, with no reinstall.

| | Free | Pro |
| --- | :---: | :---: |
| All data sources except Oracle, unlimited connections | ✅ | ✅ |
| Metadata explorer and database search | ✅ | ✅ |
| Query editor with engine-aware autocomplete | ✅ | ✅ |
| Result grid, JSON viewer, aggregates, export | ✅ | ✅ |
| Query history | Last 7 days, one connection at a time | Full history, search everywhere, compare and restore |
| Saved workspace | 25 saved items | Unlimited, with folders, versions and tags |
| Data import from a file | Create or append | Also upsert, replace, pause and resume, recovery, rejected-row report |
| Complete-source export | One at a time, uncompressed | Queue, pause and resume, compression |
| Oracle Database | | ✅ |
| Command palette, light and dark themes | ✅ | ✅ |
| Visual query builders for SQL, MongoDB and Elasticsearch | | ✅ |
| Data migration between engines | | ✅ |
| Provider health checks | | ✅ |
| AI assistant with your choice of model provider | | ✅ |

<img src="assets/query-builders.png" alt="Pro visual query builders for SQL Server, PostgreSQL, Elasticsearch and MongoDB" width="100%">

**Getting Pro:** in the app, open **Settings → Features → Plan** and choose **Sign in to unlock Pro**, then [request Pro](https://github.com/elsayedsamyeid/datacraft-studio/issues/new?template=pro_request.yml) with your email partly hidden (for example `s****@gmail.com`). Once it's enabled, sign out and in again.

## ❓ FAQ

<details>
<summary><b>Windows says it protected my PC. Is DataCraft safe?</b></summary>
<br>
Install from the <a href="https://apps.microsoft.com/detail/9P2M2SM4WMRQ">Microsoft Store</a> to avoid this prompt. The direct installer isn't code signed yet, so Windows SmartScreen doesn't recognise the publisher: choose <b>More info → Run anyway</b>. To check the download first, compare <code>Get-FileHash .\DataCraft-Studio-x64-setup.exe</code> with the SHA-256 in the <a href="https://github.com/elsayedsamyeid/datacraft-studio/releases/latest">release notes</a>.
</details>

<details>
<summary><b>How do I update?</b></summary>
<br>
Pro updates itself: when a new version is ready, click <b>Install and restart</b>. On Free, download and run the new installer over the one you have. You never need to uninstall first, and your connections and settings are kept. If you installed from the Microsoft Store, updates come through the Store.
</details>

<details>
<summary><b>Is Free really free?</b></summary>
<br>
Yes. No time limit and no connection limit. It needs a free account. Every data source except Oracle is included.
</details>

<details>
<summary><b>Does DataCraft collect data about me?</b></summary>
<br>
No. There is no telemetry. DataCraft only connects to the data sources you add, plus the DataCraft account service if you sign in for Pro.
</details>

<details>
<summary><b>Where are my passwords stored?</b></summary>
<br>
In Windows Credential Manager. They are never written to connection profiles or log files.
</details>

<details>
<summary><b>Is it open source?</b></summary>
<br>
No. DataCraft Studio is free to use but closed source. This page publishes the releases and hosts the issue tracker. See the <a href="LICENSE.md">licence</a>.
</details>

<details>
<summary><b>What about macOS and Linux?</b></summary>
<br>
Windows only for now. Choose <b>Watch → Custom → Releases</b> to hear when other platforms arrive.
</details>

## 💬 Feedback

[🐛 Report a bug](https://github.com/elsayedsamyeid/datacraft-studio/issues/new?template=bug_report.yml) ·
[💡 Request a feature](https://github.com/elsayedsamyeid/datacraft-studio/issues/new?template=feature_request.yml) ·
[⭐ Request Pro](https://github.com/elsayedsamyeid/datacraft-studio/issues/new?template=pro_request.yml)

If DataCraft Studio helps you, **give it a star** so others can find it.

---

<sub>© 2026 Sayed Masry. Free to use under the <a href="LICENSE.md">licence</a>. PostgreSQL, SQL Server, MySQL, MariaDB, SQLite, DuckDB, MongoDB, Elasticsearch, Qdrant, Excel and Parquet are trademarks of their respective owners, named only to identify the data sources DataCraft connects to.</sub>
