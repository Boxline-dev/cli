# Changelog

## 2.2.0 (unreleased)

Needs the Node SDK 3.4 (`@boxline/sdk` `^3.4.0`). Additions only.

### Added

- `boxline crawl`: `--url` (repeat for more start pages), `--captcha solve` and `--screenshot`.

## 2.1.0 (2026-10-29)

Built on the Node SDK 3.3 (`@boxline/sdk` `^3.3.0`), which has `modelKey` and the `openrouter` provider, and an API that takes them. Additions only; nothing breaks.

### Added

- **`--provider anthropic|openai|xai|google|openrouter`** on `boxline run` and `boxline extract`. With `openrouter`, `--model`
  is any OpenRouter model id, e.g. `--provider openrouter --model anthropic/claude-sonnet-4.5` (your own key only).
- **Your own model key for one run: the environment variable `BOXLINE_MODEL_KEY`** (never an option: shell history would keep
  it), sent as `modelKey` by `boxline run`, `boxline resume` and `boxline extract`. Name its provider with `--provider` (or a
  `--model` of that provider). Boxline never stores it and charges no model cost for it; the CLI never prints it. A run started
  with it needs it set again to resume (the CLI says so); a run that started on the project's or Boxline's key keeps it, and
  `boxline resume` leaves `BOXLINE_MODEL_KEY` out for it.

## 2.0.0 (2026-10-07)

Built on the Node SDK 3.0 (`@boxline/sdk` `^3.0.0`) and an API from 7 October 2026 or later.

### Breaking

- **`boxline continue <runId>` is now `boxline resume <runId>`, and the same run goes on.** It used to start a new run in the
  same session; now it is one job with one run id, and its steps and usage add up. The options are `--steps`, `--no-step-limit`,
  `--max-cost` and `--note` (the same option as before), plus `--var` and `--secret` as before; a run that is paused is also told
  that you had the browser. The summary of a run that stopped at a
  limit says `Resume: boxline resume <runId> …`. In a run you are watching, pressing Enter after a pause or a CAPTCHA resumes it.
  `boxline continue` is gone.
- **The summary's `continuable` is `resumable`** in `--json` output of `boxline run` and `boxline resume` (the agent run as the
  API returns it), and `continuedFrom` and `continuedBy` are gone from it.
- **`sessions live --json` prints the URLs of the session** (`liveUrl`, `terminalUrl`, `connectUrl`, from a read of it); the
  text output is unchanged. `boxline shell` also reads its terminal address that way.

### Added

- **`boxline run --no-browser`** (with `--shell`): a shell-only run, with no browser. The run's own session is sent as
  `session` (`--shell`, `--no-browser`, `--captcha` and `--timeout` are its settings); `--session` still works in an existing
  session, which keeps its own settings.
- **`boxline files get <id> <folder>` downloads the folder as a `.tar.gz`** (`<folder>.tar.gz` by default; `.` is the whole
  workspace; `-` prints it). It also works on a stopped session, which is read without starting a machine. A file downloads as
  before.
- `boxline usage` shows agent runs and their model cost, and how many sessions of the plan's limit are running.

## 1.0.1 (2026-10-05)

### Fixed

- `boxline run` and `boxline continue` print the agent's answer only on stdout again. Since 1.0.0 the answer also
  showed among the steps on stderr, because a run stops (and saves) its own session before it ends, which takes a few
  seconds.

## 1.0.0 (2026-10-05)

Built on the Node SDK 2.0 (`@boxline/sdk` `^2.0.0`).

### Breaking

- **`boxline sessions release` is gone: `sessions stop`, `sessions resume` and `sessions delete` replace it.**
  `sessions stop <id>` saves the session exactly as it is (the whole browser and its files) and stops billing; it is kept
  for your plan's days, then deleted. `sessions resume <id>` brings it back as it was. `sessions delete <id>` deletes it
  for good, with its recording and its logs. `sessions list --status` takes `running`, `stopped`, `deleted` and `error`
  (`paused` and `completed` are gone), and `sessions get` shows when a stopped session was stopped (and why) and when it
  will be deleted.

## 0.3.0 (2026-10-03)

Built on the Node SDK 1.3 (`@boxline/sdk` `^1.3.0`).

### Added

- `boxline credentials set` takes `--code-source totp|push|url` (where a password's 2FA codes come from: an
  authenticator key, you, or an endpoint of yours; `--2fa` is the same as `totp`), `--code-url` (the https:// address
  asked for each code or sign-in link; the signing secret is printed once) and `--code-timeout` (5 to 900 seconds a run
  waits). `--remove-2fa` takes 2FA off whatever the source was. Changing where the codes come from needs the password
  again, as the platform requires. `credentials list` names a password's code source.
- `boxline credentials push-code NAME`: sends the 2FA code or sign-in link a site emailed or texted to a run that waits
  for it. The code or link is read from a hidden prompt or from stdin, never an argument; a value that starts with
  `http://` or `https://` is a link.
- `boxline sessions login ID CREDENTIAL [--url PAGE]`: signs a session's browser in with a password credential in one
  call (a short AI run with only that credential, on its sites). A failure names the run to look at; a code that did not
  come says to push it. A login that takes too long is stopped (15 steps, plus the credential's code timeout) and
  fails with `credential_login_timeout`.

## 0.2.0 (2026-10-03)

Built on the Node SDK 1.2 (`@boxline/sdk` `^1.2.0`).

### Added

- `boxline credentials list | set | delete` for passwords and secrets. `set NAME` makes a **secret** by default, or a
  **password** with `--type password` (also implied by `--username`, `--2fa` or `--remove-2fa`, and by an existing
  password's name): `--username`, one or more `--origin` (required for a password), `--2fa` (a 2FA setup key after the
  password), `--remove-2fa`, `--scope`, `--shell`, `--description`. Passwords, 2FA keys and secret values are read from
  a hidden prompt or from stdin (a password on the first line, its 2FA key on the second), never from an argument:
  there is no option that takes one. `list` shows the type, sites, a password's user name and 2FA, a secret's preview,
  never a value.
- Making a credential that only the AI could use readable by shells (`credentials set NAME --scope shell|all`, or
  `--shell`) needs its values again, like a new `--origin`: a password with 2FA also needs `--2fa` (or `--remove-2fa`).
  The platform refuses the change otherwise.
- `boxline run --credential NAME` (repeatable): the AI may type the saved credential, as `%NAME%` or
  `%NAME.username%`, `%NAME.password%` and `%NAME.otp%`, only on its sites. A continued run keeps its credentials.

### Changed (breaking)

- `boxline secrets list | set | delete` are gone: use `boxline credentials …` (a secret is `--type secret`, the
  default). `--secret NAME` on `run`, `continue` and `tasks run` is unchanged: it still passes a value from the
  environment for one run.

## 0.1.1 (2026-10-02)

- The help's first line is Boxline's main line: the infrastructure AI agents need.

## 0.1.0 (2026-10-02)

Published on npm as `@boxline/cli` (npm refused the unscoped name `boxline`); the command is `boxline`.

The first version of the `boxline` command line, built on the Node SDK 1.0.

- `boxline login` / `logout` / `whoami`: the API key is asked for without showing it, checked, and saved in the user
  config folder with mode 600; `BOXLINE_API_KEY` and `BOXLINE_API_URL` work too.
- `boxline run "<task>"`: an agent run whose steps show live (browser tools, bash with its output, CAPTCHAs,
  hand-overs, the model's thinking); the answer goes to stdout; Ctrl+C stops the run; Enter hands the browser back
  when the agent asks for help. `--shell`, `--session`, `--model`, `--var`, `--secret NAME[@site]`, `--captcha`,
  `--keep`, `--max-steps`.
- Run limits and Continue: `boxline run` takes `--steps n` (1 to 1000) or `--steps none` / `--no-step-limit`,
  `--max-cost USD` and `--timeout SECONDS` (`--max-steps` still works). A run that stops at a limit prints what it did
  and `Continue: boxline continue <runId> …` (exit code 1); `boxline continue <runId>` (`--steps`, `--max-cost`,
  `--note`, `--var`, `--secret`) carries it on in the same session, streamed like `run`.
- Messages: while `run` or `continue` streams on a terminal, a typed line is sent to the agent (echoed as `you: …`), and
  answers the agent when it asks for help; `boxline message <runId> "<text>"` sends one from anywhere.
- `boxline sessions create --idle-timeout SECONDS`.
- `boxline search "<query>"`: titles, addresses and snippets (`--limit`, `--country`, `--language`, `--recency`), and
  with `--fetch n` the top pages as Markdown; `--json` prints the API's answer.
- `boxline tasks list` and `boxline tasks run <id>`: a saved task's run, waited for, with its result printed on stdout
  (JSON with an output schema); `--var`, `--secret NAME` (from the environment), `--session`.
- `boxline secrets list`, `boxline secrets set NAME` (the value from a hidden prompt or stdin, never an argument;
  creates the secret or gives it a new value; `--scope`, `--origin`, `--shell`, `--description`) and
  `boxline secrets delete NAME`. A word after the name is refused without being printed.
- `boxline fetch`, `screenshot`, `pdf`, `extract`, `crawl`.
- `boxline sessions list|create|get|release|live`.
- `boxline exec <id> -- <command>` (streams, exits with the command's code) and `boxline shell <id>` (an interactive
  terminal: raw mode, resize, Ctrl+D leaves).
- `boxline files ls|get|put|rm`, `boxline usage`.
- `--json` on every command; colours only on a terminal and never with `NO_COLOR`; errors with the API's request id.
