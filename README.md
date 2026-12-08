# Chrome DevTools Suite

A suite of **four zero-dependency, local-first Manifest V3 Chrome extensions** built for developers and technical researchers. Every tool runs 100% locally in your browser with zero external telemetry and zero backend servers.

> **Privacy First:** Your headers, tokens, AI streams, network logs, and research notes never leave your machine. Read the full [Privacy Policy](./PRIVACY.md).

---

## Suite Overview & Release Status

| Extension | Purpose | Chrome Web Store | Free Tier | Pro Lifetime License |
| :--- | :--- | :--- | :--- | :--- |
| **Local Bug & API Repro Bundler** | Buffer failing `fetch`/XHR requests & console errors into redacted bug reports | [Install on Chrome Web Store](https://chromewebstore.google.com/detail/local-bug-api-repro-bundl/idfhmjjiecjegbgfcdebokfpcpcfpbic) | 30-event ring buffer, secret redaction, Markdown export | [Get Pro ($24)](https://buy.polar.sh/polar_cl_814EZb4twpPbNbFRVciHb6PcjxvTVIuXSO0kK2I5H8O) — Sanitized cURL & JSON bundle export |
| **AI & SSE Stream Inspector** | Inspect live LLM `text/event-stream` & NDJSON responses, TTFT, and token metrics in DevTools | `Wave 1 · In Review` | Real-time parser, TTFT & token count | [Get Pro ($29)](https://buy.polar.sh/polar_cl_cNEiG3xQ7aQ4qTvm0hXL6BmwZlhuAlZDbtgHG4enTQD) — Tokens/sec, Chunk Inspector, JSON export |
| **Header & Auth Switcher** | Inject and toggle custom HTTP request headers via native `declarativeNetRequest` | `Wave 2 · Up Next` | Custom header profiles & domain rules | [Get Pro ($19)](https://buy.polar.sh/polar_cl_PjWXrEGi8uM5vEz371tnu7OmQNBqFRri9wdzf0rmMbp) — Unlimited profiles & JSON import/export |
| **Side Panel Research Engine** | Capture highlights, organize local notes, and export structured Markdown in Chrome's Side Panel | `Wave 2 · Up Next` | Persistent side panel notes & web clipping | [Get Pro ($19)](https://buy.polar.sh/polar_cl_xnZAU67ehCrl5ZUClYERUOSyscaLmm4gX24wj10tXf4) — Multi-notebook tags & full Markdown export |

---

## Architecture & Licensing

* **Manifest V3 Native:** Built with vanilla JavaScript and native Chrome APIs (`declarativeNetRequest`, `devtools.panels`, `sidePanel`, `chrome.storage.local`)—no bloated frameworks or external CDNs.
* **Instant Pro Activation:** Purchasing a lifetime license via Polar.sh issues a license key immediately. Paste the key into the extension's **Pro / Upgrade** view to unlock all Pro features locally.

---

## Previews

### 1. Local Bug & API Repro Bundler (`Live on Chrome Web Store`)
![Local Bug & API Repro Bundler](./screenshots/bug-bundler.png)

### 2. AI & SSE Stream Inspector (`Wave 1 · In Review`)
![AI & SSE Stream Inspector](./screenshots/ai-stream-inspector.png)

### 3. Header & Auth Switcher (`Wave 2 · Up Next`)
![Header & Auth Switcher](./screenshots/header-switcher.png)

### 4. Side Panel Research Engine (`Wave 2 · Up Next`)
![Side Panel Research Engine](./screenshots/side-panel-research.png)

---

## Support & Issues

Found a bug or have a feature request? Open a ticket in the [Issues tab](https://github.com/LordOfMachine/chrome-devtools-suite/issues).
