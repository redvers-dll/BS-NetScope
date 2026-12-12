<div align="center">

# BADSECTOR - BS-NetScope

### HTTP/HTTPS Traffic Inspector, MITM Proxy Rules Engine & Request Lab

[![Platform](https://img.shields.io/badge/Platform-Windows%20Desktop-0a0a0a?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI0QwRkUwMSI%2BPHBhdGggZD0iTTIgMmg5LjV2OS41SDJWMnptMTAuNSAwSDIydjkuNWgtOS41VjJ6TTIgMTIuNWg5LjVWMjJIMnYtOS41em0xMC41IDBIMjJWMjJoLTkuNXYtOS41eiIvPjwvc3ZnPg%3D%3D)](https://badsector.cc)
[![Proxy](https://img.shields.io/badge/Proxy-HTTP%20%26%20HTTPS%20Decrypt-0a0a0a?style=for-the-badge&logo=wireshark&logoColor=D0FE01)](https://badsector.cc)
[![Export](https://img.shields.io/badge/Export-cURL%20%7C%20C%23%20%7C%20Py%20%7C%20HAR-0a0a0a?style=for-the-badge&logo=fastapi&logoColor=D0FE01)](https://badsector.cc)
[![API](https://img.shields.io/badge/Local%20API-JSON%20Traffic%20Feed-D0FE01?style=for-the-badge&logo=json&logoColor=0a0a0a)](https://badsector.cc)

<p align="center">
  <b>Capture, decrypt, inspect, and modify HTTP/HTTPS traffic in real time.</b><br/>
  Built with <b>per-process traffic attribution</b>, <b>Root CA HTTPS decryption</b>, <b>JWT &amp; Secret scanning</b>, <b>interception &amp; throttling rules</b>, a built-in <b>Request Lab</b>, and a <b>Local AI / Script JSON API</b>, all inside one dark Obsidian + Neon Lime studio.
</p>

<p align="center">
  <a href="#why-bs-netscope">Why BS-NetScope</a> &bull;
  <a href="#live-traffic-inspector">Traffic Inspector</a> &bull;
  <a href="#proxy--interception-rules">Proxy &amp; Rules</a> &bull;
  <a href="#request-lab">Request Lab</a> &bull;
  <a href="#studio-settings--local-api">Settings &amp; API</a> &bull;
  <a href="#privacy-safety--intended-use">Privacy &amp; Safety</a>
</p>

<br/>

<img src="Github1.png" alt="BS-NetScope - Main Preview" width="100%" />

</div>

> [!IMPORTANT]
> **Authorized Debugging, API Testing & Educational Use Only:** BS-NetScope is designed for software developers, QA engineers, and security researchers to debug, audit, and test their own applications, APIs, and authorized networks. **Do not** intercept, decrypt, or modify traffic on networks or systems without explicit permission.

---

## Why BS-NetScope?

Debugging desktop apps, background services, and API clients often requires juggling multiple heavy tools just to see what requests a process is sending.

**BS-NetScope** combines a fast local proxy, deep packet inspection, and an interactive API tester in one lightweight workspace:

- **Per-Process Attribution:** Instantly see which Windows executable (`svchost.exe`, `vivaldi.exe`, or your own app) made each request, alongside HTTP method, status code, host, path, content type, size, and latency (`ms`).
- **One-Click HTTPS Decryption:** Toggle **HTTPS Decrypt** with integrated **Root CA** certificate management to inspect encrypted payloads, headers, cookies, and `JWT` tokens.
- **Instant Code Generation & Exports:** Convert any captured request to **cURL**, **C#**, or **Python (`Py`)** in one click, or export full sessions as **HAR** and **CSV**.
- **Built for Automation & Mobile Testing:** Bind the proxy to `0.0.0.0` for LAN/mobile devices or enable the **Local AI / Script JSON API** (`http://127.0.0.1:8889/api/traffic`) to stream captured traffic into your own scripts.

---

## Live Traffic Inspector

Monitor live HTTP/HTTPS traffic on your configured proxy port (default `:8888`) with instant filtering, deep inspection, and built-in secret detection.

| Feature | What It Does |
| :--- | :--- |
| **Capture & HTTPS Decrypt** | Start/stop capture (`F5`), toggle **HTTPS Decrypt**, manage the local **Root CA**, and clear logs (`Ctrl+K`). |
| **Quick Filters & Search** | Filter instantly by `ALL`, `JSON`, `JS/CSS`, `IMG`, `4xx/5xx`, `HTTPS`, or search across traffic (`Ctrl+F`). |
| **Host Pinning & Tree View** | Focus on a single target with **Pin Selected Host** or switch to **Tree View** for structured host/path grouping. |
| **Deep Search & Scan Secrets** | Search inside payloads and automatically scan captured traffic for exposed tokens, keys, or secrets. |
| **Request Inspector** | View `Headers`, `Body`, `Cookies`, `JWT`, `Hex`, and `Raw` views, with one-click **cURL**, **C#**, and **Py** snippet generation. |
| **Response Inspector** | Inspect `Headers`, `Body`, `Cookies`, `Preview`, `Hex`, and `Raw` responses with expandable split panes. |
| **HAR / CSV Export & Terminal** | Export captured sessions to `HAR` or `CSV`, or open the built-in diagnostic **Terminal**. |

<div align="center">
  <img src="Traffic.png" alt="BS-NetScope - Live Traffic Inspector" width="100%" />
</div>

---

## Proxy & Interception Rules

Intercept, mock, rewrite, or throttle live traffic without modifying your application code.

### 8 Interception Rule Types
Match any target using `URL / HOST CONTAINS` and apply live rules on the fly:
- **`Block`:** Return a custom HTTP status code (e.g., `403`) immediately.
- **`Map Local`:** Serve a local file instead of hitting the remote server.
- **`Map Remote`:** Redirect matching requests to another remote endpoint or staging server.
- **`Rewrite Hdr`:** Inject, modify, or strip request/response HTTP headers.
- **`Breakpoint`:** Pause matching outgoing requests for live manual editing before forwarding.
- **`Resp BP`:** Pause incoming responses before they reach the client application.
- **`Replace Body`:** Dynamically find and replace content inside request or response bodies.
- **`SSL Bypass`:** Configure SSL handling overrides for local testing scenarios.

### Network Throttling (Latency Simulation)
Simulate real-world slow connections directly from the Rules panel:
- **`OFF`** | **`150 ms`** | **`500 ms`** | **`1200 ms`**

<div align="center">
  <img src="Proxy%26Rules.png" alt="BS-NetScope - Proxy & Interception Rules" width="90%" />
</div>

---

## Request Lab

Craft, replay, and benchmark HTTP requests directly inside BS-NetScope without leaving the app:
- **HTTP Methods:** `GET`, `POST`, `PUT`, and `DEL`.
- **Headers & Body Editors:** Edit `Name: Value` request headers and `JSON / RAW` payloads cleanly.
- **Replay & cURL Import:** Click **Send**, stress-test endpoints with **Repeat x5**, **Import cURL**, or **Save** / **Load** request templates.
- **Live Response Viewer:** Displays status code, response time (`ms`), payload size, and full formatted headers + JSON body.

<div align="center">
  <img src="RequestLab.png" alt="BS-NetScope - Request Lab" width="90%" />
</div>

---

## Studio Settings & Local API

Configure interface scaling and proxy engine behavior for desktop, mobile, or automated script workflows:
- **Interface Scale (`85% - 120%`):** Switch between `85%`, `90%`, `100%`, `110%`, and `120%`.
- **Listen Port:** Configure the local proxy port (default `8888`).
- **Allow LAN / Mobile Devices (`Bind 0.0.0.0`):** Expose the proxy on your local network (e.g., `192.168.0.131:8888`) to inspect traffic from phones, tablets, or other test machines.
- **Local AI / Script JSON API:** Enable `http://127.0.0.1:8889/api/traffic` to query live captured traffic programmatically from scripts or AI agents.
- **Keyboard Shortcuts:** `F5` Capture &bull; `Ctrl+F` Filter &bull; `Ctrl+K` Clear.

<div align="center">
  <img src="Settings.png" alt="BS-NetScope - Studio Settings" width="90%" />
</div>

---

## Privacy, Safety & Intended Use

- **Local-Only Inspection:** All captured packets, Root CA keys, interception rules, and Request Lab templates stay locally on your machine.
- **Controlled LAN & API Access:** LAN binding (`0.0.0.0`) and the Local JSON API (`127.0.0.1:8889`) are disabled by default and enabled only when explicitly toggled by the operator.
- **Authorized Testing Only:** BS-NetScope is intended strictly for debugging your own software, testing APIs, and conducting authorized security or network analysis.

---

<div align="center">

### Want to see BS-NetScope in action?

Explore the full **BADSECTOR** suite, live previews, and more tools on our website.

<br/>

[![Explore BS-NetScope at badsector.cc](https://img.shields.io/badge/EXPLORE%20FULL%20SUITE%20AT-BADSECTOR.CC-D0FE01?style=for-the-badge&labelColor=0a0a0a&logo=rocket&logoColor=D0FE01)](https://badsector.cc)

<br/><br/>

<sub>&copy; BADSECTOR &bull; <a href="https://badsector.cc">badsector.cc</a> &bull; BS-NetScope</sub>

</div>
