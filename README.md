# Invokeable CLI

Test how AI agents use your product, from the terminal. The CLI is `invokeable`, with the short name `ivk`.

This repository publishes the CLI's release binaries. Each release carries every binary, a `release.json` manifest and `SHA256SUMS`.

## Install

```sh
# macOS or Linux, with Homebrew
brew install invokeablehq/tap/invokeable

# macOS or Linux, without Homebrew
curl -fsSL https://invokeable.com/install.sh | sh

# Any platform with Node.js 22 or later, including Windows
npm install -g invokeable
```

Then sign in:

```sh
ivk login
```

## Use it from a coding agent

Ask Claude Code, Codex, Cursor or another MCP client to connect to Invokeable. It runs journeys through `ivk mcp serve`:

```sh
claude mcp add --scope user invokeable -- ivk mcp serve
```

Documentation: https://invokeable.com/docs/cli/overview

## Verify a download

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing
```

Questions or problems: https://invokeable.com/docs
