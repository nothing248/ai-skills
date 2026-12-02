---
name: steel-auth-persistence
description: Manage interactive logins and browser profile persistence.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [steel, browser, authentication, profile, persistence, login, session]
    related_skills: [steel-browser, steel-reliability]
---

# Steel Auth & Profile Persistence

Guidelines for managing user logins, profile cookie persistence, and authentication status verification across browser sessions using Steel CLI.

## When to Use

Use this skill when:
- Setting up interactive browser sessions where the user needs to scan QR codes or type 2FA/login credentials via live view.
- Persisting and flushing auth state (cookies, local storage) into a named Steel profile (`hermes`).
- Verifying login persistence across browser session restarts for multi-platform publishing platforms (Bilibili, WeChat Official Platform, Douyin, Xiaohongshu).

## Interactive Login Workflow

When creating a browser session for manual user authentication (e.g., QR code scanning, 2FA, phone verification via live view):

1. **Extended Timeout Configuration & Environment Proxy Extraction**:
   Pass create-time timeout flags to prevent session termination while the user interacts, and dynamically extract proxy settings from `$STEEL_PROXY_URL`:
   ```bash
   # Extract proxy URL from environment variable STEEL_PROXY_URL if available
   PROXY_URL="${STEEL_PROXY_URL:-}"
   PROXY_ARG=""
   if [ -n "$PROXY_URL" ]; then
     PROXY_ARG="--proxy $PROXY_URL"
   fi

   steel --json browser start \
     --session "$SESSION" \
     --profile hermes \
     --update-profile \
     $PROXY_ARG \
     --timeout 3600000 \
     --inactivity-timeout 1800000
   ```
   *Rationale*: Default 10-minute inactivity timeouts cut off multi-platform logins or slow QR scans. Setting `--inactivity-timeout 1800000` (30 mins) ensures stability during manual user interaction.

2. **Share Live Viewer**:
   Provide the live viewer URL for remote interaction:
   ```bash
   steel browser live --session "$SESSION"
   ```

3. **Explicit Profile Flush & Stop**:
   Once the user completes logins, explicitly stop the session to commit cookies, local storage, and tokens into the profile:
   ```bash
   steel --json browser stop --session "$SESSION"
   ```

## Multi-Platform Auth Verification Workflow

To verify login persistence across session restarts:

1. Launch a fresh test session specifying `--profile hermes --update-profile` and `$PROXY_ARG`.
2. Open target backend URLs per platform:
   - **Bilibili**: `https://member.bilibili.com/platform/home` (Title: `创作中心 - 哔哩哔哩弹幕视频网`)
   - **WeChat Official Platform**: `https://mp.weixin.qq.com/` (Assert redirect to `cgi-bin/home?token=...`, Title: `公众号`)
   - **Douyin Creator Center**: `https://creator.douyin.com/` (Assert redirect to `/creator-micro/home`, Title: `抖音创作者中心`)
   - **Xiaohongshu Creator Platform**: `https://creator.xiaohongshu.com/` (Assert redirect to `/new/home`, Title: `小红书创作服务平台`)
3. Assert page title and final URL using `steel browser get title` and `steel browser get url`.
4. Stop the test session after verification to keep the profile state clean.
