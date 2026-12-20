# Setup Guide — ads-automation-kit

> All setup steps run inside the **Google Antigravity CLI (`agy`)**.  
> Authentication matches [SlavaWagner/ai-ads-pipeline](https://github.com/SlavaWagner/ai-ads-pipeline) and [SlavaWagner/swa-google-ads-mcp](https://github.com/SlavaWagner/swa-google-ads-mcp) byte-for-byte.

---

## Option A — Reuse Existing Credentials (`ai-ads-pipeline` / `swa-google-ads-mcp`)

If you already completed OAuth2 authentication in either `ai-ads-pipeline` or `swa-google-ads-mcp`, simply import your `config.json`:

```bash
agy
ads-automation-kit config-import /path/to/ai-ads-pipeline/config.json
ads-automation-kit install-agy
ads-automation-kit status --live
```

Alternatively, point the environment variable directly to your shared credentials file without copying it:

```bash
export ADS_KIT_CONFIG="/absolute/path/to/config.json"
```

---

## Option B — Fresh Google Ads API v26 OAuth2 Setup

> **Developer Token Retired (September 9, 2026):** Google officially retired Google Ads API Developer Tokens on **September 9, 2026**. **No Developer Token and no MCC (Manager) account are required.** API access and quotas are managed directly via your **Google Cloud Project**.

### 1. Step-by-Step Google Cloud Console & OAuth Consent Screen Setup

1. **Create or select a Google Cloud Project** at [https://console.cloud.google.com/](https://console.cloud.google.com/).
2. **Enable the Google Ads API**: Navigate to **APIs & Services → Library**, search for **Google Ads API**, and click **Enable**.
3. **Choose API Access Level** in **Google Cloud Console → Google Ads API → Overview**:
   - **Test Access** is automatic (15,000 operations/day on test accounts).
   - Apply directly in the Cloud Console for **Explorer Access** (2,880 ops/day on live accounts, usually auto-approved), **Basic Access** (15,000 ops/day, requires brand verification), or **Standard Access** (unlimited).
4. **Configure the OAuth Consent Screen** (**Google Auth Platform → Branding / Audience / Data Access**):
   - Choose **External** (or **Internal** for Google Workspace organizations).
   - Fill in your **App name** and **Contact email**.
   - Under **Data Access**, add the scope `https://www.googleapis.com/auth/adwords`.
   - Under **Audience → Test users**, add your Google Ads account email (required while in External Testing mode).
5. **Create an OAuth 2.0 Client ID** (**Google Auth Platform → Clients → Create Client**):
   - Choose **Desktop app** (recommended), or **Web application** and add Authorized Redirect URI:
     ```
     http://localhost:8085
     ```
   - Copy your **`clientId`** and **`clientSecret`**.
6. **Gather your Google Ads `customerId`** (10 digits) and optional **`loginCustomerId`** (only needed if accessing a client account through an MCC) — **no Developer Token needed!**

### 2. Run Interactive Setup inside Antigravity CLI

```bash
agy
npm install
npm link
ads-automation-kit setup
```

During `setup`, the CLI will:
1. Store your Customer ID, optional MCC `loginCustomerId`, OAuth2 Client ID & Secret, API Version (`v26`), and Gemini API Key (default `"antigravity"` for Antigravity Bridge mode) into `config.json` (no Developer Token required).
2. Start a temporary local HTTP listener on **`http://localhost:8085`** and open your browser to authorize scope `https://www.googleapis.com/auth/adwords` (`access_type=offline&prompt=consent`).
3. Persist both `refreshToken` and `accessToken` (`tokenExpiry` with a 300-second pre-expiry buffer).
4. Offer to register the **56-tool MCP Server** automatically inside `~/.gemini/config/mcp_config.json`.

### 3. Headless / Server Token Renewal

To refresh an expired `accessToken` non-interactively on a remote host:

```bash
ads-automation-kit refresh-token
```

Or re-run full browser OAuth2 consent:

```bash
ads-automation-kit auth
```

---

## Verification Checklist

```bash
# 1. Inspect local config, registered tools (56), agents (25), and MCP config
ads-automation-kit status --live

# 2. Run automated self-test suite (works offline without live Google Ads tokens)
npm test

# 3. Preview a non-interactive read-only campaign report as JSON
ads-automation-kit run campaign --date-range LAST_7_DAYS --json

# 4. Sync Change History into Episodic Memory
ads-automation-kit run change-history-listener --non-interactive
```

---

## Troubleshooting

- **Guard exits with "PREREQUISITE REQUIRED: GOOGLE ANTIGRAVITY CLI"**: Always start inside `agy` (or register the MCP server via `ads-automation-kit install-agy`, which injects `AGY_SESSION: "1"` automatically). For local CI/debugging, pass `--inside-agy`.
- **API Access / Quota Errors (`PERMISSION_DENIED` or `QUOTA_EXCEEDED`)**: Check your Google Cloud Project's access level in **Google Cloud Console → Google Ads API → Overview** (Test Access only works on Google Ads test accounts; apply for Explorer, Basic, or Standard Access for live accounts).
- **`USER_PERMISSION_DENIED` on sub-account**: Ensure `loginCustomerId` is set to the 10-digit **Manager (MCC)** account ID that owns access to the client `customerId`. Use the `account-explorer` agent (`Hierarchy` & `Switch` menu options) to verify IDs and switch cleanly.
- **Port `8085` already in use**: Close any local dev server running on port 8085 before running `ads-automation-kit auth`.
