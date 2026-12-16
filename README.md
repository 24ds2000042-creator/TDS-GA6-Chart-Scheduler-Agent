# Autonomous Cloud Watcher for GA6 ("The Chart Without a CSV")

A beginner-friendly, cloud-hosted AI agent built on **GitHub Actions** and **Playwright** that monitors GA6 while you sleep—even when your laptop is completely shut down.

---

## Privacy & Safety Notice (Read First)

Before setting up this project, follow these rules to keep your student account and API keys safe:

1. **Keep your output repo separate:** Create a dedicated public repository (e.g., `ga6-chart-output`) strictly for the final graded files (`report.json`, `README.md`, `extract.txt`). Never store session files or debug dumps there.
2. **Never commit session files or keys:** Do **not** upload `storage_state.json`, `storage_state.b64.txt`, your GA6 URL, or any API tokens into any repository. Always store credentials inside **Settings → Secrets and variables → Actions**.
3. **Runtime URL masking:** The watcher uses GitHub Actions' `::add-mask::` command to redact dynamic chart links (which contain your student email and `quizSign` token) from workflow logs if a network timeout or error traceback occurs.
4. **Clean up after scoring `1/1`:** Once GA6 records `Best score: 1`, switch your watcher repository to **Private** (or delete the workflow run logs from the **Actions** tab) and revoke your temporary GitHub Personal Access Token.

---

## Recent Reliability & Safety Upgrades

* **False-Positive Window Guard:** Verifies that a valid chart link (`Open your chart`) actually exists before attempting extraction, automatically reloading the GA6 page if a transient `"Loading..."` glitch occurs.
* **Dynamic Token Redaction:** Registers scraped chart URLs with `::add-mask::` prior to browser navigation so sensitive query strings are masked as `***` in public logs.
* **Crash Notification Support:** Fails loudly on unexpected exit codes (while keeping exit code `0` for completion and `42` for normal 5-hour handoffs) so GitHub sends an email alert if anything breaks.
* **Zero-Quota Public Runner Option:** Supports running in a clean public repository so continuous polling uses unlimited free GitHub Actions minutes instead of exhausting the 2,000-minute/month private-repo limit.

---

## How It Works

* **Watcher Repository (`ga6-chart-watcher`):** Runs `chart_watcher.py` inside GitHub Actions, clicks **Refresh status** every 25 seconds, and automatically chains a new 5-hour run before GitHub's 6-hour job timeout.
* **Output Repository (`ga6-chart-output`):** Receives a single sanitized commit containing `report.json`, `README.md`, and `extract.txt`, then submits the exact commit permalink to GA6 until `Best score: 1` is recorded.

---

## Prerequisites

1. A **GitHub account**.
2. An **AI Pipe** or **OpenAI API key**.
3. **`uv`** installed on your laptop (needed once to export your GA6 login session):
   * **Windows (PowerShell):**
     ```powershell
     powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
     ```
   * **Mac / Linux (Terminal):**
     ```bash
     curl -LsSf https://astral.sh/uv/install.sh | sh
     ```

---

## Step 1: Create Two GitHub Repositories

1. **Create the Public Output Repository:**
   * Go to [github.com/new](https://github.com/new).
   * Name it `ga6-chart-output`, set visibility to **Public** (required so the GA6 grader can read `report.json`), check **Add a README file**, and click **Create repository**.
2. **Create the Watcher Repository:**
   * Go to [github.com/new](https://github.com/new) again and name it `ga6-chart-watcher`, check **Add a README file**, and click **Create repository**.
   * **Visibility Tip (Important):** Free GitHub accounts include **2,000 Actions minutes/month** for **Private** repositories (~33 hours of continuous polling), whereas **Public** repositories receive **unlimited free Actions minutes**. Because all credentials live in encrypted GitHub Secrets and dynamic URLs are masked, setting `ga6-chart-watcher` to **Public** prevents your workflow from being blocked mid-night—just ensure you never commit any session files into it.

---

## Step 2: Create a GitHub Personal Access Token

Your agent needs a token to push `report.json` to your output repository and re-trigger its own 5-hour schedule.

1. Click your GitHub profile picture (top-right) → **Settings**.
2. Scroll to the bottom of the left sidebar → **Developer settings**.
3. Click **Personal access tokens** → **Tokens (classic)** → **Generate new token (classic)**.
4. Set **Note** to `ga6-watcher`, set **Expiration** to `7 days`, and check both **`repo`** and **`workflow`**.
5. Click **Generate token** and copy the `ghp_...` string immediately.

---

## Step 3: Export Your GA6 Login Session (One-Time Local Step)

Cloud servers cannot complete Google SSO/2FA interactively. You will log in once on your computer and export your browser session state as a Base64 string.

1. Create a temporary folder on your computer and place `capture_login.py` inside it.
2. Open `capture_login.py` and replace `PASTE_YOUR_GA6_URL_HERE` with your actual GA6 assignment page URL.
3. Run the following commands in your terminal inside that folder:
   ```bash
   uv run --with playwright playwright install chromium
   uv run capture_login.py
   ```
4. Sign in with your IITM Google account in the browser window that opens until **Question 2 ("The chart without a CSV")** is visible, then return to your terminal and press **Enter**.
5. Copy the entire single-line Base64 string inside `storage_state.b64.txt`.

---

## Step 4: Add the 5 Secrets to `ga6-chart-watcher`

1. Open your **`ga6-chart-watcher`** repository on GitHub.
2. Go to **Settings** → **Secrets and variables** → **Actions** → **New repository secret**.
3. Add these **5 secrets** using the exact names below:

| Secret Name | Value to Paste |
|---|---|
| `GA6_STORAGE_STATE` | The entire Base64 text from `storage_state.b64.txt` |
| `GA6_URL` | Your full GA6 assignment page URL |
| `OPENAI_API_KEY` | Your AI Pipe or OpenAI API key |
| `GH_PAT` | The `ghp_...` token from Step 2 |
| `PUBLIC_REPO` | `<YOUR_GITHUB_USERNAME>/ga6-chart-output` (without `https://github.com/`) |

4. **Delete** `storage_state.json` and `storage_state.b64.txt` from your computer once saved.

---

## Step 5: Add the Watcher Code and Workflow

Upload or create these files in your **`ga6-chart-watcher`** repository:

1. **`chart_watcher.py`** — The main polling, multi-layer chart extraction, sanitization, and submission script.
2. **`.github/workflows/ga6_scheduler.yml`** — The GitHub Actions workflow with unbuffered live logs (`PYTHONUNBUFFERED: "1"`), automatic 5-hour re-dispatching (exit code `42`), and loud failure reporting for unexpected crashes.
3. **`.gitignore`** — Prevents accidental commits of local session or debug files.

---

## Step 6: Enable Crash Email Alerts & Watch Your Repository

So you do not have to manually check logs to spot an error:

1. **Enable GitHub Actions Failure Emails:**
   * Go to GitHub **Settings** (profile menu) → **Notifications** → scroll to **Actions**.
   * Set **Notify me** to check **Email** and **Only notify for failed workflows**, then click **Save**.
2. **Watch Your Repository:**
   * Open your **`ga6-chart-watcher`** repository home page, click the **Watch** button in the top-right corner, and select **All Activity** (the button will update to **Unwatch**). GitHub only sends workflow failure emails for repositories you are actively watching.

---

## Step 7: Start the Watcher & Verify

1. Open the **Actions** tab in **`ga6-chart-watcher`**.
2. Click **GA6 Chart Scheduler** in the left sidebar.
3. Click **Run workflow** → green **Run workflow** button.
4. Open the running job → **watch** → **Run chart watcher**. Within ~1 minute, you should see:
   ```text
   [11:12:55] Closed. Sleeping 25s...
   [11:13:22] Closed. Sleeping 25s...
   ```

Once those lines appear, your login session and polling loop are verified and you can safely shut down your laptop.

---

## Troubleshooting

* **"Run workflow" button is missing:** Check `.github/workflows/ga6_scheduler.yml` for YAML indentation errors (spaces only, no tabs).
* **`ERROR: Session expired` in logs:** Re-run `capture_login.py` locally and update the `GA6_STORAGE_STATE` secret.
* **Actions usage blocked at 2,000 minutes:** Your watcher repository is set to Private and exhausted the monthly free tier. Confirm no secrets were ever committed to files, switch the repository visibility to **Public** under **Settings → Danger Zone**, and restart the workflow.
