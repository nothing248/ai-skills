---
name: bitwarden-credentials
description: Retrieve login credentials, API keys, passwords, tokens, and secrets safely via Bitwarden CLI (bw) without leaking them into stdout, logs, or LLM context. Always use this skill whenever a task or workflow requires authentication, passwords, API keys, access tokens, environment secrets, or service logins (e.g., Docker, npm, GitHub, cloud CLIs, curl with auth headers, database credentials)—even if the user does not explicitly mention Bitwarden or bw. (需要获取登录凭据、API 密钥、密码或 Token 时必须触发，优先通过 bw 安全检索并用管道/子shell注入，严禁明文泄露。)
license: MIT
compatibility: Requires Bitwarden CLI (bw) and jq for safe field filtering.
metadata:
  author: Hermes Agent
  version: "1.0.0"
  tags:
    - bitwarden
    - credentials
    - security
    - secret-management
---

# Bitwarden Credential Retrieval & Security Skill

## When to Use

Use whenever a task, script, or workflow requires login credentials, API keys, passwords, tokens, or other secrets—even if the user has not mentioned Bitwarden directly.

## Core Rules & Workflow

### 1. Automatic Session & Status Handling

Before searching Bitwarden, verify `bw` availability and ensure an active unlocked session without prompting the user unnecessarily:

```bash
# Check status and auto-unlock via password file when available
if [ -z "$BW_SESSION" ] && [ -f "$HOME/.config/bitwarden/password.txt" ]; then
    export BW_SESSION=$(bw unlock --passwordfile "$HOME/.config/bitwarden/password.txt" --raw 2>/dev/null)
fi

bw status | jq -r '.status'
```

Handle the vault status as follows:
- **`unlocked`**: Proceed directly to search (run `bw sync >/dev/null 2>&1` only if a recently added item is missing).
- **`locked`**: If `BW_SESSION` could not be initialized automatically, inform the user that the Bitwarden vault is locked and ask them to unlock it (e.g., `export BW_SESSION=$(bw unlock --raw)`). Never ask the user to paste their master password into chat.
- **`unauthenticated`**: Inform the user to log in via `bw login` in their terminal before retrying.

### 2. Search & Retrieval Priority

1. **Check Bitwarden First**: Always search Bitwarden via `bw` before asking the user for credentials.
2. **Metadata-Only Search (Critical)**: `bw list items --search` returns full JSON objects including passwords and secret fields. Always pipe through `jq` to inspect only non-secret identifiers so secrets never enter stdout or the LLM conversation context:
   ```bash
   # Safe search: inspect only id, name, username, and custom field names
   bw list items --search "<service_name>" | jq '[.[] | {id, name, username: .login.username, fields: [.fields[]?.name]}]'
   ```
3. **Disambiguation**: If multiple matching items are returned, select by exact item `id` (preferred) or ask the user which non-secret item name/username to use.
4. **User Escalation**: Only prompt the user for credentials if Bitwarden returns no matching records, `bw` is unavailable, or vault authentication/unlocking fails.

### 3. Secret Protection (Prevent Context Leakage)

Why this matters: Anything printed to stdout or stderr by a command becomes part of the LLM conversation history and terminal logs. Once a secret enters context, it cannot be un-seen.

- **Never Log or Echo Secrets**: Never run bare `bw get password`, `bw get item`, `echo "$SECRET"`, `printenv`, or `set -x` where secret values would be printed to stdout, stderr, files, or LLM context.
- **Direct Pipe & Subshell Injection**: Extract specific fields via `jq` into environment variables or pipe directly into target commands via stdin:
  ```bash
  # Example 1: Extract custom field into env var without outputting
  export API_KEY=$(bw get item "<item_id_or_name>" | jq -r '.fields[] | select(.name=="API_KEY").value')

  # Example 2: Extract standard login password into env var without outputting
  export SERVICE_PASS=$(bw get password "<item_id_or_name>")

  # Example 3: Pipe password directly to a CLI command via stdin
  bw get password "<item_id_or_name>" | docker login -u "<username>" --password-stdin
  ```
- **Scope & Cleanup**: When running one-off commands with injected secrets, prefer a subshell `( export API_KEY=...; <command> )` or `unset` sensitive environment variables once done, and ensure downstream commands do not echo back headers or credentials (e.g., avoid `curl -v` when passing `Authorization` headers).
- **Avoid Unsafe Fallback**: Do not write secrets to temporary plaintext files on disk to pass them around unless a tool strictly requires a credential file with restricted `0600` permissions (and clean it up immediately afterward).
