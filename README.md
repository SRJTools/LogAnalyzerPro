<div align="center">

# Log Analyzer Pro

**Did somebody get in? Open the log and find out.**

Offline attack analysis for web-server and WAF logs, built for DFIR, SOC and Blue Teams

Apache · Nginx · IIS · FortiWeb · Cloudflare · AWS WAF · Azure WAF · ModSecurity · Imperva · F5 · any CSV

[![Latest release](https://img.shields.io/github/v/release/SRJTools/LogAnalyzerPro?label=release)](https://github.com/SRJTools/LogAnalyzerPro/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/SRJTools/LogAnalyzerPro/total)](https://github.com/SRJTools/LogAnalyzerPro/releases)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4)
![Offline](https://img.shields.io/badge/100%25-offline-2e7d4f)

### [Download for Windows](https://github.com/SRJTools/LogAnalyzerPro/releases/latest)

[Why](#why-log-analyzer-pro) · [Screenshots](#screenshots) · [Features](#features) · [Formats](#supported-formats) · [Install](#install) · [Command line](#command-line) · [Limits](#what-it-cannot-tell-you)

<!-- IMAGE: docs/screenshots/overview.png -->
<img src="docs/screenshots/overview.png" width="900" alt="Overview: two attackers probably got in, with the most dangerous attackers, a web shell and a timeline">

</div>

## Why Log Analyzer Pro?

A web server may have been hit. You have a few gigabytes of access logs and no time to build a SIEM pipeline.

Most log viewers show you thousands of attack attempts. Log Analyzer Pro answers the question that comes next: **did any of them work?**

| | |
|---|---|
| **A verdict for every attack** | Blocked, Failed, Inconclusive, Possible success or Likely success, always with the reason. |
| **The attacker's story** | Every step of one address in order: scan, SQL injection, password guessing, login, upload, web shell, download. |
| **Web shells found by behaviour** | Not only by known file names. Each finding lists its reasons and what to do next. |
| **Evidence you can hand over** | HTML or PDF report with the original log lines, their line numbers and the SHA-256 of every log. |
| **Fully offline** | No cloud, no account, no telemetry. Safe for sensitive incident data. |
| **Any file size** | Logs larger than your memory are still read completely. |

## Screenshots

### Attack Stories
One row per attacker, the most dangerous first. Click any request to see it in the log.

<!-- IMAGE: docs/screenshots/attack-stories.png -->
<img src="docs/screenshots/attack-stories.png" width="900" alt="Attack story of one address with verdicts and MITRE ATT&CK techniques">

### Web shell detection
Why the script is suspicious, who used it, and the next step.

<!-- IMAGE: docs/screenshots/web-shell.png -->
<img src="docs/screenshots/web-shell.png" width="900" alt="A probable web shell with nine reasons and the requests to it">

### Alerts, log grid, dashboard and charts

<table>
<tr>
<td width="50%"><b>Alerts</b>, with why each one fired<br>
<!-- IMAGE: docs/screenshots/alerts.png -->
<img src="docs/screenshots/alerts.png" alt="Alerts sorted by risk with request details"></td>
<td width="50%"><b>Log grid</b>, with filters and a timeline<br>
<!-- IMAGE: docs/screenshots/log-grid.png -->
<img src="docs/screenshots/log-grid.png" alt="Log grid filtered to one attacker"></td>
</tr>
<tr>
<td width="50%"><b>Dashboard</b><br>
<!-- IMAGE: docs/screenshots/dashboard.png -->
<img src="docs/screenshots/dashboard.png" alt="Dashboard with totals and top lists"></td>
<td width="50%"><b>Charts</b><br>
<!-- IMAGE: docs/screenshots/charts.png -->
<img src="docs/screenshots/charts.png" alt="Requests per hour, traffic per day, status codes and top addresses"></td>
</tr>
</table>

### Dark theme

<!-- IMAGE: docs/screenshots/dark.png -->
<img src="docs/screenshots/dark.png" width="900" alt="Attack Stories in the dark theme">

<sub>All screenshots show generated demo data with addresses reserved for documentation and testing.</sub>

## Features

### Investigation
- **Overview** answers in one sentence, then lists the top attackers, web shells and the time of the attack.
- **Verdicts** compare the server's answer with ordinary requests to the same page.
- **MITRE ATT&CK** techniques for the steps of a story.
- **Cases** keep your bookmarks, notes and a status per attacker. You are warned when a log has changed since the case was saved.
- **Block list** of high-risk addresses, ready for a firewall. Review it before you block.

### Detection
- SQL injection, XSS, path traversal, command injection (including Log4Shell), SSRF, web shells, scanners, and password guessing from one address.
- **Sigma rules** for web-server logs: 13 included, and you can add your own `.yml` files.
- **Offline IOC lists**: addresses, networks, domains, URLs and user-agents.
- **Trusted sources**, so your own scanner or monitoring is not reported as an attacker.
- **Your proxies**: behind a load balancer or CDN, the real visitor is read from `X-Forwarded-For`.
- Requests a WAF blocked are recognised from the WAF's own fields.

### Search and analysis
- Filter by address, URL, method, status, country, time or any field of the log. Regular expressions are supported.
- Excel-style column filters, and right-click *Filter = this value*.
- Drag on the timeline to see one period.
- Dashboard and charts follow the current filter.
- GeoIP country and city, with a free database you choose.

### Workflow
- Drag and drop files, merge several logs, or add a WAF log to an access log.
- Reads `.log`, `.txt`, `.csv`, `.json` and `.gz`.
- Real-time monitoring of an active log, including rotation.
- Export the report (HTML, PDF), the grid (CSV, JSON), the statistics (HTML, PDF) or the alerts (CSV).
- Light and dark themes, and keyboard shortcuts for common actions (press `F1`).

### Speed
- All CPU cores are used, and the window stays usable while loading.
- In our test, a 10.4 GB log with 60 million lines was analysed in under 2 minutes, using less than 1 GB of memory on 2 CPU cores.

## Supported formats

The format is recognised automatically for each file.

| Category | Sources |
|---|---|
| **Web servers** | Apache, Nginx (access and error logs), IIS |
| **WAF and CDN** | FortiWeb, Cloudflare, AWS WAF, Azure WAF and Front Door, Google Cloud Armor, ModSecurity, Akamai, Imperva, F5 ASM |
| **Load balancers and firewalls** | AWS ALB, CloudFront, HAProxy, FortiGate, Sophos |
| **Anything else** | Any CSV or TSV, and exports from Splunk or Elastic |

If a guess is wrong, use **File → Open With Format**.

## Install

1. Download the latest `LogAnalyzerPro-x.y.z-win64-setup.exe` from [Releases](https://github.com/SRJTools/LogAnalyzerPro/releases/latest).
2. Run the installer. Everything it needs is included.
3. Open **Log Analyzer Pro** and drop a log on the window.

> [!NOTE]
> **"Windows protected your PC"?** The installer is not code-signed yet, so SmartScreen warns about an unknown publisher.
> First compare the file with the `.sha256` published with the release:
>
> ```
> certutil -hashfile LogAnalyzerPro-x.y.z-win64-setup.exe SHA256
> ```
>
> If the values match, choose **More info → Run anyway**.

## Command line

`lap.exe` is installed next to the program. It uses the same rules and lists, so it fits into scripts.

```bat
lap access.log older.log.gz --report report.html --json result.json --blocklist block.txt
lap access.log --ioc feed.txt --trusted office.txt --proxy 10.0.0.0/8
```

## GeoIP (optional, free)

1. Download [DB-IP City Lite](https://db-ip.com/db/lite.php) or MaxMind GeoLite2-City in `.mmdb` format, and unpack it.
2. Choose the file under **Analysis → Set GeoIP Database**. The program remembers it.

## What it cannot tell you

- A verdict is based on response codes and sizes. It shows you where to look; it is not proof. **Always confirm on the server.**
- A WAF log alone often cannot show whether an attack worked. Add the access log of the web server to get the answer.
- Password guessing spread over many addresses, with only a few tries from each, is not detected yet.
- Standard access logs do not contain POST bodies, so attacks sent only in the body are not visible.

## Feedback

Found a bug, or need another log format? [Open an issue](https://github.com/SRJTools/LogAnalyzerPro/issues/new). A few sample lines help a lot; please remove sensitive data first.

If Log Analyzer Pro saved you time in an investigation, please star the repo. It helps other defenders find it.

---

<div align="center">

Built by [Sohaib JadAllah](https://www.linkedin.com/in/sohaibjadallah), DFIR analyst and developer · Part of [SRJTools](https://github.com/SRJTools), tools for the defensive security community

</div>
