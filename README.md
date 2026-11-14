<div align="center">

# 🛡️ Log Analyzer Pro

### Fast, offline log analysis for web servers & WAFs — built for DFIR, SOC and Blue Teams

**Apache · Nginx · IIS · FortiWeb · Cloudflare · AWS WAF · Azure WAF · ModSecurity · Imperva · F5 · any CSV**

[![Latest release](https://img.shields.io/github/v/release/SRJTools/LogAnalyzerPro?style=for-the-badge&label=release&color=2ea44f)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/SRJTools/LogAnalyzerPro/total?style=for-the-badge&color=0a84ff)](../../releases)
[![Stars](https://img.shields.io/github/stars/SRJTools/LogAnalyzerPro?style=for-the-badge&color=f5c518)](../../stargazers)
<br>
![Platform](https://img.shields.io/badge/Windows%2010%2F11-x64-0078D6?style=flat-square&logo=windows&logoColor=white)
![Offline](https://img.shields.io/badge/100%25-offline-success?style=flat-square)
![No telemetry](https://img.shields.io/badge/no-telemetry-success?style=flat-square)
![C++ / Qt](https://img.shields.io/badge/native-C%2B%2B%20%2F%20Qt-00599C?style=flat-square&logo=cplusplus&logoColor=white)

<br>

<a href="../../releases/latest"><img src="https://img.shields.io/badge/⬇%20Download%20for%20Windows-2ea44f?style=for-the-badge" height="42" alt="Download for Windows"></a>

<br><br>

[Features](#-features) · [Screenshots](#-screenshots) · [Supported formats](#-supported-formats) · [Install](#-install) · [GeoIP](#-geoip-optional-free)

<br>

<img src="docs/screenshots/dashboard.png" alt="Log Analyzer Pro dashboard" width="900">

</div>

---

## ✨ Why Log Analyzer Pro?

You've got a web server that may have been hit, a few gigabytes of access logs, and no time to build a SIEM pipeline. Log Analyzer Pro opens them **straight on your workstation** and gets you to the evidence fast.

| | |
|---|---|
| ⚡ **Handles millions of lines** | Loads 2M+ lines in parallel on all CPU cores. The window never shows "Not Responding". |
| 🎯 **From alert to evidence in one click** | Every detection links to the exact request that triggered it and shows which signature matched. |
| 🔒 **Fully offline** | No cloud, no account, no telemetry. Safe for sensitive incident data. |
| 🧩 **One tool, many log sources** | Formats are auto-detected per file. You can merge files of different formats into one view. |
| 📦 **Zero setup** | One installer. Qt, the MSVC runtime and all DLLs are bundled. |

---

## 📸 Screenshots

<table>
  <tr>
    <td width="50%"><b>Log grid</b><br><img src="docs/screenshots/grid.png" alt="Log grid"></td>
    <td width="50%"><b>Alerts → the exact request</b><br><img src="docs/screenshots/alerts.png" alt="Alerts"></td>
  </tr>
  <tr>
    <td width="50%"><b>Charts</b><br><img src="docs/screenshots/charts.png" alt="Charts"></td>
    <td width="50%"><b>Dark mode</b><br><img src="docs/screenshots/dark.png" alt="Dark mode"></td>
  </tr>
</table>

---

## 🚀 Features

### 🔍 Search & filtering
- Search by IP (boundary-aware), URL, method, user-agent, referrer, country, status, date range, bots/attacks, or regex.
- **Per-column filters on any field** with an Excel-style value checklist.
- Right-click any cell and choose **Filter = this value**. Every source column also gets its own search box.
- Search and filters run in the background. UI pauses stay under 50 ms even on 2M rows.

### 🛡️ Security detection
- Attack flagging for **SQLi, XSS, path traversal, command injection (including Log4Shell)** and scanners.
- Bot detection and **brute-force correlation**.
- Requests the WAF blocked are flagged using the WAF's own fields.
- **Every alert is listed**, even hundreds of thousands of them. You can search, sort, filter by rule or severity, and export to CSV.

### 📊 Statistics & visualization
- Hits, unique visitors and bandwidth.
- Top URLs, IPs, referrers, countries, browsers and OS.
- Status code breakdown and traffic over time.
- **GeoIP** country and city for every IP (IPv4 and IPv6).

### ⚙️ Workflow
- Inputs: `.log` / `.txt` / `.gz` / `.csv` / `.json`.
- Access **and** Error logs. Merge, append, or open each file separately.
- **Remote logs** over HTTP/HTTPS, and *Open With Format…* for files that aren't auto-detected.
- **Real-time monitoring** that tails an active log and handles rotation.
- **Export** exactly what you see to CSV, JSON, HTML or PDF. CSV export is protected against formula injection.
- Polished **light & dark** themes.

---

## 📂 Supported formats

| Category | Sources |
|---|---|
| **Web servers** | Apache (Common / Combined), Nginx, IIS W3C |
| **WAF / CDN (JSON)** | Cloudflare, AWS WAF, Azure WAF, Google Cloud Armor, ModSecurity, Akamai |
| **Syslog key=value** | FortiWeb, FortiGate, Sophos |
| **CEF / LEEF** | Imperva, F5 ASM |
| **Generic** | Any CSV/TSV with a header row. Every source field becomes a column. |

---

## 📥 Install

1. Download the latest `LogAnalyzerPro-x.y.z-win64-setup.exe` from **[Releases](../../releases/latest)**.
2. Run the installer. It adds Start-menu and Desktop shortcuts.
3. Launch **Log Analyzer Pro**, then go to **File → Add Access Log…**.

> [!NOTE]
> **"Windows protected your PC"?** The installer isn't code-signed yet, so SmartScreen warns about an unknown publisher. Click **More info → Run anyway**.
> You can verify your download against the `.sha256` file published with each release:
> ```
> certutil -hashfile LogAnalyzerPro-1.2.0-win64-setup.exe SHA256
> ```

---

## 🌍 GeoIP (optional, free)

1. Download the free GeoLite2-City database: [GeoLite2-City.mmdb.gz](https://cdn.jsdelivr.net/npm/geolite2-city/GeoLite2-City.mmdb.gz). Unzip the `.gz` to get the `.mmdb` file.
2. In the app, go to **Analysis → Set GeoIP Database…** and pick the file. The app remembers it for next time.
3. Refresh the database monthly to keep it up to date.

A **DB-IP Lite** `.mmdb` file works too.

---

## 📝 Changelog

See the [Releases](../../releases) page for what's new in each version.

## 🐞 Feedback

Found a bug or have a log format you'd like supported? [Open an issue](../../issues/new). Sample lines (sanitized) help a lot.

---

<div align="center">

### ⭐ If Log Analyzer Pro saved you time during an investigation, please star the repo. It helps other defenders find it.

**Built by [Sohaib JadAllah](https://www.linkedin.com/in/sohaibjadallah)**, DFIR analyst & developer
Part of **[SRJTools](https://github.com/SRJTools)**, open tools for the defensive security community.

</div>
