# Core Companion bug reports

[Search existing reports](https://github.com/Capital-Coin/Core-Companion-Issues/issues) · [Open a web issue](https://github.com/Capital-Coin/Core-Companion-Issues/issues/new) · [Core Companion on Modrinth](https://modrinth.com/mod/core-companion)

This is the public issue tracker for Core Companion on Fabric, Forge and NeoForge. Anyone can read the issues.

## Report from Minecraft without an account

If your build has **Post publicly**, you can send a report from Minecraft without a GitHub or Cloudflare account. **Auto-send is off by default.**

1. Open **Journal → Report a Bug**. You can also use **Settings → Debug → Open Bug Reports**.
2. Select **View Report** for a saved error. To create a report, select **Report a Bug** and choose the feature and symptom.
3. Check the preview and destination. Choose **Send Report**, read the public posting notice and select **Post publicly**. Cancel to keep it on your device.

Cloudflare receives the report and GitHub Actions posts it under a bot account. The tracker checks for reports on a five-minute schedule. Delivery can take longer. Matching reports are grouped, so a repeat may not open a new issue. If the game reports a failed send, you can retry it from the journal.

The report includes the mod and Minecraft versions, loader, report type, feature, symptom or error category, and count. Detected errors and crashes can include up to eight Core Companion class names and line numbers. Cloudflare sees your network address when you connect. The report excludes that address, player names, chats, prompts, API keys, logs and file paths.

**Enable public auto-send** is an optional, separate choice. It covers new eligible errors and recovered crashes. Manual reports still require confirmation. Choose **Auto-send ON** in Bug Reports to switch it off.

## Report or comment on GitHub

For older builds or extra reproduction steps, [open a web issue](https://github.com/Capital-Coin/Core-Companion-Issues/issues/new) or comment on a matching issue. Posting on the website requires signing in to GitHub and shows your username publicly.

- Include your Core Companion version, Minecraft version and loader.
- Describe the steps, what you expected and what happened. Mention singleplayer or multiplayer and how often the problem happens.
- Leave out API keys, chats, prompts, account details, server addresses, world saves and full logs.
- File separate issues for unrelated bugs.
