# Plan: the netmapper CLI

This is a plan, not a promise. No code exists yet. The design, the phases
and the versions can change before and during the work.

## Scope

The CLI is a program you run by typing a command, for example
`netmapper devices search 10.0.4.17 --json`. It will serve two groups:

- **People:** quick answers without clicking through pages, scripts, and
  scheduled jobs such as a nightly export.
- **Scripts and AI agents:** fixed JSON output and fixed exit codes, so a
  small change in wording cannot break them.

Planned areas, in rough order:

| Area | What you will be able to do (planned) |
|---|---|
| Health | Check that the server is up and which version it runs. |
| Devices | List devices, and find one by IP address, MAC address or name. |
| Topology | See which switch and port a device is on. |
| Alerts | List open alerts and read their details. |
| Scans | See when the last scan ran and if it worked. |
| Exports | Export devices and topology as JSON, CSV and graph formats. |
| Changes | Start a scan, acknowledge alerts, change settings, always with a dry run. |
| MCP | Offer NETMapper actions as MCP tools to AI assistants. |

Not planned: anything the server does not allow. The CLI calls the same API
as the web app.

## Design principles

1. **JSON for machines.** With `--json`, the output is one JSON document,
   on success and on error. Human text goes to stderr.
2. **Fixed exit codes.** Each number names one kind of problem, for example
   "not found" or "rate limited".
3. **Discoverable.** A `schema` command will list every command, its options
   and the shape of its answer.
4. **Safe changes.** Every command that changes something will have a
   `--dry-run`. Destructive commands will need `--yes` when no person is at
   the keyboard.
5. **Read-only mode.** A `--read-only` setting will block every change
   command before it reaches the server. We plan to recommend it for every
   agent.
6. **Tokens stay secret.** The CLI signs in with NETMapper API tokens. We
   plan no `--token` flag, because a token on the command line lands in shell
   history. Tokens come from a file that only you can read, from stdin, or
   from an environment variable.
7. **TLS always checked.** The CLI will check certificates. A self-signed
   install can trust its own certificate after you confirm its fingerprint.
8. **Untrusted text made safe.** Device names come from the network, and
   anyone can set them. The CLI will make them safe for terminals, CSV and
   graph files.
9. **Few dependencies.** The plan is Python with the standard library only.
   Every package that enters later gets an origin and security check.

## The API it uses

The CLI will work against the documented NETMapper HTTP API. Core plans to
publish an OpenAPI snapshot of that API. The CLI tests will check every
route and field the CLI uses against that snapshot.

Core also plans these server changes for API clients:

- A fixed API version field, so the CLI knows which server it talks to.
- The token scope in the "who am I" answer, so the CLI knows what its token
  may do.
- Safer API tokens, including tokens for service users (planned for 0.2.0).
- New tokens get an `nmt_` prefix (planned for 0.2.0), so secret scanners can
  find leaked tokens. Old tokens keep working.

## The MCP mode

MCP (Model Context Protocol) is a standard way for AI apps to find and call
tools. The plan:

- `netmapper mcp serve` runs on your own computer and talks through stdin
  and stdout. It opens no network port.
- It uses the same code, token and rules as the CLI.
- **Read-only by default.** It offers tools such as "list devices" and
  "show open alerts".
- The person who sets up the MCP client can add a few more tools with
  explicit flags, for example "start a scan". The AI model cannot change
  these flags.
- Some actions are never offered over MCP: deletes, token management,
  settings changes, user changes, extension management and host actions.

Why read-only matters: an AI agent can make mistakes, and text from the
network can try to trick it. A read-only agent can read, but it cannot
delete or change anything.

## Phases

| Phase | What | Planned for |
|---|---|---|
| 0. Server preparation | OpenAPI snapshot, API version field, token scope in the "who am I" answer, safer tokens, `nmt_` prefix | NETMapper Core 0.1.x and 0.2.0 |
| 0b. More server help | Finer token scopes, server-side paging for large device lists | Core 0.5.0 and 0.7.0 |
| 1. Read-only CLI | Health, devices, topology, alerts, scan status, JSON output, `schema` | NETMapper 1.1 |
| 2. Changes | Start scans, acknowledge alerts, change settings, all with a dry run | After phase 1 |
| 3. MCP | `netmapper mcp serve`, read-only by default | After phase 2 |

The 1.x version for phases 2 and 3 is not set yet.

## What users can expect

- Nothing to install yet. This repository has no code.
- When the work starts, the first release will only read data. It will not
  change anything on the server.
- One read-only token per agent will be the recommended setup.
- The CLI will have its own version number. It will name the range of
  NETMapper server versions it supports.

## Open questions

- How the CLI ships: a Python package, a container image, or both. The
  package name is not checked yet.
- The lowest Python version it supports.
- The default output for people: a table, or JSON when the output goes to a
  script.
- The prefix for environment variables.
- Whether the CLI may use the OS keyring for tokens later.
- How the server records reads by agents in the audit log.
- How the CLI version maps to server versions.
