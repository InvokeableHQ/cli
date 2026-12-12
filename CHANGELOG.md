# Changelog

Binaries for each version are on the [releases page](https://github.com/InvokeableHQ/cli/releases).

## 0.2.0 (6 December 2026)

- `ivk fix` opens Invokeable's fix pull request for a finding and follows it until the pull request opens. A passing rerun lists the findings it resolved.
- Journeys and findings can be named by part of their name, by a short ID or the full ID. At a terminal, leaving the name out opens a picker.
- Coding agents connected over MCP (`ivk mcp serve`) can run every Invokeable operation the CLI can.
- The CLI reaches the customer actions that used to be web-only.
- A new look: the Visor mark, framed panels and tables, and live progress while a run is going. Results stay readable whatever the terminal's background.
- A fix can't be planned for a finding that is already closed.

## 0.1.5 (6 December 2026)

- The CLI exits quietly when its output is piped into a command that stops early, such as `head`.

## 0.1.4 (6 December 2026)

- Journeys of an archived product leave the journey list and refuse to run, with a clear reason.

## 0.1.3 (6 December 2026)

- Generic commands list their input fields and check them before calling.
- Numeric fields stay numeric, and an unavailable test agent is explained.
- Onboarding fixes: no empty product at the plan limit, status names a missing plan, and setup names undescribed results.
- Journeys of a product connected from a file say it needs a URL or GitHub connection.

## 0.1.2 (5 December 2026)

- `ivk j run` prepares Invokeable's test agent when a product has none.

## 0.1.1 (5 December 2026)

- Connecting never opens a browser for agents, names the credential step, and `credential` can wait.
- `ivk j run --wait` waits for a restarting product sandbox, then starts the run.
- Waits survive a brief network or server error.

## 0.1.0 (4 December 2026)

- First public release: `invokeable` and `ivk` for macOS, Linux and Windows, on Homebrew, npm and the install script.
