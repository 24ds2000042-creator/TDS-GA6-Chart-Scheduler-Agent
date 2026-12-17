# Autonomous Cloud Watcher for GA6 ("The Chart Without a CSV")

A beginner-friendly, cloud-hosted AI agent built on **GitHub Actions** and **Playwright** that monitors GA6 while you sleep—even when your laptop is completely shut down.

---

## Privacy & Safety Notice (Read First)

Before setting up this project, follow these rules to keep your student account and API keys safe:

1. **Keep your output repo separate:** Create a dedicated public repository (e.g., `ga6-chart-output`) strictly for the final graded files (`report.json`, `README.md`, `extract.txt`). Never store session files or debug dumps there.
2. **Never commit session files or keys:** Do **not** upload `storage_state.json`, `storage_state.b64.txt`, your GA6 URL, or any API tokens into any repository. Always store credentials inside **Settings → Secrets and variables → Actions → Secrets**.
3. **Runtime URL masking:** The watcher uses GitHub Actions' `::add-mask::` command to redact dynamic chart links (which contain your student email and `quizSign` token) from workflow logs, and keeps chart screenshots strictly in RAM.
4. **Clean up after scoring `1/1`:** Once GA6 records `Best score: 1`, switch your watcher repository to **Private** (or delete the workflow run logs from the **Actions** tab) and revoke your temporary GitHub Personal Access Token.

---

## Recent Reliability, Accuracy & Notification Upgrades

* **Deep Line & Bar Chart Scraping:** Extracts data from same-origin network payloads, D3-bound SVG elements (`__data__`), ECharts, Chart.js, Plotly, Highcharts, direct SVG point hovering, and live body-text tooltip diffing so line-chart peaks and valleys are never skipped.
* **Zero-LLM Primary + Multi-Provider Vision Fallback:** Parses structured chart data locally in Python first (0 API calls), then automatically falls back across **Gemini (`gemini-4-hydrogen` → `gemini-3.8-flash`)** and **AI Pipe OpenAI (`gpt-6-luna` → `gpt-4o-mini`)** with an in-memory chart screenshot—eliminating `RateLimitError` failures without re-scraping.
* **Idempotent Git Commit & Grading Wait:** Checks `git status --porcelain` before committing so unchanged retries never crash, waits up to 15 seconds for GA6 to finish grading, and automatically switches from deterministic parsing to multimodal Vision LLMs if a first submission does not score `1/1`.
* **Automatic Email Alerts (Solved & Crashed):** Opens a generic GitHub Issue (`GA6 Solved: Best score 1/1 achieved`) on exit code `0` and fails loudly on unexpected crashes, while keeping 5-hour handoffs (`exit_code 42`) silent.
* **Zero-Quota Public Runner Option:** Supports running in a clean public repository so continuous polling uses unlimited free GitHub Actions minutes instead of exhausting the 2,000-minute/month private-repo limit.

---

## Prerequisites

1. A **GitHub account**.
2. An **AI Pipe / OpenAI API key** and (strongly recommended) a free **Google AI Studio Gemini API key** from [aistudio.google.com/apikey](https://aistudio.google.com/apikey) so you are immune to AI Pipe rate limits.
3. **`uv`** installed on your laptop (needed once to export your GA6 login session):
   * **Windows (PowerShell):**
     ```powershell
     powershell -ExecutionPolicy ByPass -c "irm [https://astral.sh/uv/install.ps1](https://astral.sh/uv/install.ps1) | iex"
     ```
   * **Mac / Linux (Terminal):**
     ```bash
     curl -LsSf [https://astral.sh/uv/install.sh](https://astral.sh/uv/install.sh) | sh
     ```

---

## Step 1: Create Two GitHub Repositories

1. **Create the Public Output Repository:**
   * Go to [github.com/new](https://github.com/new).
   * Name it `ga6-chart-output`, set visibility to **Public** (required so the GA6 grader can read `report.json`), check **Add a README file**, and click **Create repository**.
2. **Create the Watcher Repository:**
   * Go to [github.com/new](https://github.com/new) again (or click **Use this template** if enabled) and name it `ga6-chart-watcher`, check **Add a README file**, and click **Create repository**.
   * **Visibility Tip:** Free **Private** repositories get 2,000 Actions minutes/month (~33 hours of continuous polling), while **Public** repositories get **unlimited free Actions minutes**. Because all credentials live in encrypted GitHub Secrets and dynamic URLs are masked, setting `ga6-chart-watcher` to **Public** prevents mid-night quota lockouts.

---

## Step 2: Create a GitHub Personal Access Token

1. Click your GitHub profile picture (top-right) → **Settings** → **Developer settings** (bottom of left sidebar).
2. Click **Personal access tokens** → **Tokens (classic)** → **Generate new token (classic)**.
3. Set **Note** to `ga6-watcher`, set **Expiration** to `7 days`, and check both **`repo`** and **`workflow`**.
4. Click **Generate token** and copy the `ghp_...` string immediately.

---

## Step 3: Export Your GA6 Login Session (One-Time Local Step)

1. Create a temporary folder on your computer and place `capture_login.py` inside it.
2. Open `capture_login.py` and replace `PASTE_YOUR_GA6_URL_HERE` with your actual GA6 assignment page URL.
3. Run:
   ```bash
   uv run --with playwright playwright install chromium
   uv run capture_login.py
