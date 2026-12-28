# RooAGI Desktop components

Releases of this repository carry the manifest that RooAGI Desktop reads to
offer optional components (Settings → Components and the first-launch setup
guide).

## Components

Every component is available for macOS, Windows and Linux, on x64 and arm64.

| Component | Version | What Desktop uses it for | Comes from | License | Since release |
| --- | --- | --- | --- | --- | --- |
| GitHub Copilot runtime (`copilot`) | 2.0.4 | Copilot chats and workers | [npm](https://www.npmjs.com/package/@microsoft/copilot-sdk) | MIT | v1 |
| Codex CLI (`codex-cli`) | 0.174.0 | Codex chats and workers | [openai/codex](https://github.com/openai/codex) | Apache-2.0 | v1 |
| Claude Code CLI (`claude-code-cli`) | 2.1.337 | Claude chats and workers | [npm](https://www.npmjs.com/package/@anthropic-ai/claude-code) | [Anthropic's terms](https://github.com/anthropics/claude-code) | v1 |
| Antigravity CLI (`antigravity-cli`) | 1.6.4 | Antigravity chats and workers | [Google](https://antigravity.google/download) | [Google's terms](https://antigravity.google/terms) | v2 |
| GitHub tools (`github-tools`) | 2.3.0 | Pull requests, issues, code and checks | [github/github-mcp-server](https://github.com/github/github-mcp-server) | MIT | v1 |
| Git (`git`) | 2.56.1 | Each task's own copy of a Project, and merging it back | [desktop/dugite-native](https://github.com/desktop/dugite-native) | GPL-2.0 | v2 |

All are optional except Git, which Desktop versions that support it install by
themselves.

**LibreOffice** is used for Excel previews but is not a download here. Install it
from [libreoffice.org](https://www.libreoffice.org/download/download-libreoffice/).

## How it works

- `components.json` is attached to each release. Desktop reads
  `releases/latest/download/components.json`. The copy in this repository is the
  newest release's.
- For each component and platform it lists an HTTPS address, the archive's
  SHA-256 and size, and the file to run. Desktop checks the SHA-256 before it
  installs anything.
- The components are not copied here. The manifest points at the publisher's own
  download and only records its checksum.

This repository holds no source code. The manifest is built by RooAGI Desktop's
`npm run components:manifest`. Each component keeps its publisher's license.

To use another manifest, put `{ "manifestUrl": "https://…" }` in
`<RooAGI data folder>/components/config.json`.
