+++
name = "flow.proc.config-miro"
description = "Walk-through guide for setting up a Miro sync profile. Navigates the user through finding their Miro board ID, generating a permanent access token in the Miro developer portal, and registering it via the dft CLI. Credentials never enter the LLM context."
license = "Proprietary. See LICENSE.md"
+++

# Configure Miro Sync

> ⚠️ **Stub skill** — This skill is a placeholder. Full guide steps will be expanded before production sync work begins. The core credential-safety pattern and non-secret configuration steps are documented below.

## Security Principle

This skill **NEVER** asks you to share your Miro API token or any credential value with the LLM. All credential values are registered via the `dft` CLI only. The LLM configures the non-secret parts of the sync profile and confirms the CLI command was run — it never requests or sees the credential value itself.

---

## Steps

### Step 1 — Gather Non-Secret Details

The following information is non-sensitive and safe to share with the LLM:

Ask the user:
- "What is the Miro Board ID you want to sync? (visible in the board URL: `miro.com/app/board/{BOARD_ID}/`)"
- "What is the Miro API base URL? (default: `https://api.miro.com`)"
- "What would you like to name this sync profile? (e.g. `miro-main`, `miro-design`)"

Record: `{board-id}`, `{api-url}`, `{profile-id}`.

---

### Step 2 — Generate Your Miro Access Token

Guide the user through token creation in their browser:

1. Go to **[miro.com/app/settings/user-profile/apps](https://miro.com/app/settings/user-profile/apps)**
2. Click **"Create new app"** (or select an existing app if you have one)
3. Give the app a name (e.g. `dft-sync`)
4. Under **"App Credentials"**, locate the **"Access token"** section
5. Click **"Generate token"**
6. Select the required scopes: at minimum `boards:read` and `boards:write`
7. Click **"Create token"**
8. **Copy the token to your clipboard** — you will need it for the next step

> ⚠️ Do not paste the token here. Copy it to your clipboard and keep it ready for the CLI command in Step 3.

---

### Step 3 — Register Credentials via CLI

Instruct the user to run the following in their terminal (replacing `{profile-id}` with their chosen profile name):

```bash
dft config set-secret {profile-id}.token
```

The CLI will prompt for the token value securely (input is hidden). Paste the token when prompted.

Confirm with the user: "Did the command complete without errors?"

> The LLM does not need to see the token value. Only confirm the command ran successfully.

---

### Step 4 — Write the Sync Profile Block

Once credentials are registered, write the non-secret sync profile to `.flow/config.toml`:

```toml
[sync.profiles.{profile-id}]
kind = "miro"
url = "{api-url}"
board = "{board-id}"
key = "{profile-id}.token"
on-error = "stop"
max-retries = 1
```

Also add the environment variable mapping for the credential reference:

```toml
[env]
{PROFILE_ID_UPPER}_TOKEN = "{profile-id}.token"
```

Review the written block with the user and confirm it is correct.

---

### Step 5 — Verify (Future)

Once `dft sync --dry-run` is available, instruct the user to run:

```bash
dft sync --dry-run {profile-id}
```

Until then, confirm the profile block is syntactically valid TOML and the credential was registered successfully.

---

## Return

When this skill completes, return to `flow.proc.setup` Step 3 (or the calling context) and continue with workflow binding configuration.

<!-- dft:verified:lJjh9WaKmOCHlBL+UQgpQ7jUL3NXm6JiWfrUKD5KcaA=:flow.proc.config-miro:0.1.1:2026-07-28T13:22:44Z -->
