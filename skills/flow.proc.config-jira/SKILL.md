+++
name = "flow.proc.config-jira"
description = "Walk-through guide for setting up a JIRA sync profile. Navigates the user through finding their JIRA instance URL and project key, generating an API token in their browser, and registering it via the dft CLI. Credentials never enter the LLM context."
license = "Proprietary. See LICENSE.md"
+++

# Configure JIRA Sync

> ⚠️ **Stub skill** — This skill is a placeholder. Full guide steps will be expanded before production sync work begins. The core credential-safety pattern and non-secret configuration steps are documented below.

## Security Principle

This skill **NEVER** asks you to share your JIRA API token, password, or any credential value with the LLM. All credential values are registered via the `dft` CLI only. The LLM configures the non-secret parts of the sync profile and confirms the CLI command was run — it never requests or sees the credential value itself.

---

## Steps

### Step 1 — Gather Non-Secret Details

The following information is non-sensitive and safe to share with the LLM:

Ask the user:
- "What is your JIRA instance URL? (e.g. `https://your-org.atlassian.net`)"
- "What is the JIRA project key? (e.g. `PROJ`, `DFT`, `XCEL`)"
- "What email address is associated with your JIRA account?"
- "What would you like to name this sync profile? (e.g. `jira-main`, `jira-proj`)"

Record: `{instance-url}`, `{project-key}`, `{email}`, `{profile-id}`.

---

### Step 2 — Generate Your JIRA API Token

Guide the user through token creation in their browser:

1. Go to your JIRA instance: `{instance-url}`
2. Click your **profile avatar** in the top-right corner
3. Select **"Manage account"**
4. Go to the **"Security"** tab
5. Under **"API tokens"**, click **"Create and manage API tokens"**
6. Click **"Create API token"**
7. Give it a label (e.g. `dft-sync`) and click **"Create"**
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
kind = "jira"
url = "{instance-url}"
email = "{email}"
project = "{project-key}"
key = "{profile-id}.token"
on-error = "continue"
max-retries = 3
retry-delay = "30s"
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

When this skill completes, return to `flow.proc.setup` Step 3 (or the calling context) and continue with Miro configuration or workflow bindings.

<!-- dft:verified:lJjh9WaKmOCHlBL+UQgpQ7jUL3NXm6JiWfrUKD5KcaA=:flow.proc.config-jira:0.1.1:2026-07-28T13:22:44Z -->
