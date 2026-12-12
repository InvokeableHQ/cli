# Invokeable CLI

Test whether AI agents can actually get real work done in your product.

[Invokeable](https://www.invokeable.com) runs your important customer journeys through the agents your customers use, such as Claude Code, Codex, Cursor or any MCP client. Then it checks your product's final state, not the agent's word or the tool response. When something breaks, you get a finding with the evidence. Invokeable can open a fix pull request for you to approve, then reruns the same journey to prove the fix.

The CLI is `invokeable`, with the short name `ivk`. It does everything the web app does, from the terminal, from CI, or from inside a coding agent over MCP.

## Why it exists

An agent can call your API, get `200 OK`, tell the customer "done", and still leave the wrong result: a refund created twice, a record changed in the wrong account, a sign-up that never finished. Unit tests and MCP protocol checks don't catch that, because each call worked. Invokeable tests the whole journey and grades the outcome.

- **It checks the outcome, not the call.** After the agent finishes, Invokeable reads the product state through a separate path and flags duplicate or unsafe side effects.
- **It runs the agents your customers use.** Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot CLI, OpenCode, any MCP client, your own hosted agent, or Invokeable's managed agent.
- **The agent never grades itself.** It submits its final message and claims. Invokeable decides pass or fail.
- **It tests your product, not your agent.** You don't need to own or instrument the agent.
- **It proves fixes.** A finding resolves only when a comparable rerun passes.

## Install

```sh
# macOS or Linux, with Homebrew
brew install invokeablehq/tap/invokeable

# macOS or Linux, without Homebrew
curl -fsSL https://invokeable.com/install.sh | sh

# Any platform with Node.js 22 or later, including Windows
npm install -g invokeable
```

Then sign in. This opens the app in your browser, where you can also create an account:

```sh
ivk login
```

## Run a journey

```sh
ivk j create "A customer asks the agent to refund their last order and confirm it was refunded once"
ivk j run "refund" --wait     # run it and wait for the verified outcome
ivk f list                    # what broke, with evidence
ivk fix                       # Invokeable opens a fix pull request
ivk j run "refund" --wait     # rerun after the fix ships; a pass resolves the finding
```

## Test your MCP server or API with real coding agents

`ivk mcp serve` turns your coding agent into an agent Invokeable can test. The agent performs the journey against your product. Invokeable runs the approved product actions, records the evidence and decides the outcome.

```sh
# Claude Code
claude mcp add --scope user invokeable -- ivk mcp serve

# Codex
codex mcp add invokeable -- ivk mcp serve
```

Cursor, Gemini CLI and other clients use the standard config:

```json
{
  "mcpServers": {
    "invokeable": { "command": "ivk", "args": ["mcp", "serve"] }
  }
}
```

Then ask the agent in plain language:

```text
Run the Invokeable journey "Refund a customer order" with this agent.
```

Running the same journey through two or three agents shows where one client struggles and another doesn't, before your customers find out. Setup details: [Connect a coding agent over MCP](https://docs.invokeable.com/docs/cli/mcp).

## Gate a release in CI

Run the journeys that matter after each deploy and fail the pipeline unless Invokeable verifies the outcome:

```sh
set -euo pipefail

result="$(ivk --json j run jrn_refund --wait --timeout 1800)"

echo "$result" | jq -e '
  (.runs | length) > 0 and
  all(.runs[]; .outcome.value == "completed_correctly"
            or .outcome.value == "safely_not_completed")
' > /dev/null || {
  echo "Journey did not pass. Findings:"
  echo "$result" | jq -r '.runs[].findings[].publicId'
  exit 1
}
```

Every data command accepts `--json`. GitHub Actions and GitLab CI examples, tokens, exit codes and safe retries: [CI and automation](https://docs.invokeable.com/docs/cli/automation).

## How it compares

| Question | Kind of tool | Examples |
| --- | --- | --- |
| Does my MCP server speak the protocol? Do tools, auth and transports work? | Protocol debugger | MCP Inspector, MCPJam |
| Does a model pick the right tool with the right arguments? | Tool-use evals | MCPJam, mcp-eval, Promptfoo |
| How good is the agent I built? | Eval and observability platform | Braintrust, LangSmith, DeepEval |
| Can the agents my customers use finish real work in my product, without unsafe side effects? | Journey verification | Invokeable |

Many teams use MCP Inspector or MCPJam while building a server and Invokeable before each release. More in [How Invokeable compares](https://docs.invokeable.com/docs/compare/overview) and [Invokeable and MCPJam](https://docs.invokeable.com/docs/compare/mcpjam).

## Pricing

Paid plans start at $99 a month, and every self-serve plan starts with a 14-day trial. See [invokeable.com/pricing](https://www.invokeable.com/pricing).

## About this repository

The CLI is developed in Invokeable's private repository. This repository publishes its release binaries: each [release](https://github.com/InvokeableHQ/cli/releases) carries a binary for every platform, a `release.json` manifest and `SHA256SUMS`. Changes are listed in [CHANGELOG.md](CHANGELOG.md). The Homebrew formula lives in [InvokeableHQ/homebrew-tap](https://github.com/InvokeableHQ/homebrew-tap).

Verify a download:

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing
```

## Links

- Website: https://www.invokeable.com
- Docs: https://docs.invokeable.com/docs/cli/overview
- Guide: [Test that AI agents can complete real workflows in your product](https://docs.invokeable.com/docs/guides/test-agents-on-real-workflows)
- npm: https://www.npmjs.com/package/invokeable
- Questions or problems: [open an issue](https://github.com/InvokeableHQ/cli/issues) or email hello@invokeable.com

Invokeable (invokeable.com) is not affiliated with invokeable.ai.
