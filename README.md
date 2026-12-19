# netmapper-cli

The future command-line tool for [NETMapper](https://github.com/NX1X/NETMapper).
Later, it will also include an MCP server, so AI assistants can work with
NETMapper through it. The MCP mode will be read-only by default.

> [!NOTE]
> **Status: planned, no code yet.** This repository holds the plan only.
> Everything here is a plan and can change.

## What it will be

- A command you run in a terminal, for example `netmapper devices list`.
- JSON output for scripts and automation, with fixed exit codes.
- It uses NETMapper API tokens to sign in.
- It talks to the documented NETMapper HTTP API. It can do nothing that the
  server does not allow.
- Later, an MCP mode. MCP (Model Context Protocol) is a standard way for AI
  apps to find and call tools.

The web app stays the main tool for people. The CLI is an extra option.

## When

The CLI is planned for **NETMapper 1.1**, after 1.0. NETMapper Core
prepares the server side before that, from the 0.1.x and 0.2.0 releases on.
[docs/PLAN.md](docs/PLAN.md) has the scope, the phases and the open
questions.

## Links

- NETMapper Core: <https://github.com/NX1X/NETMapper>
- Website: <https://netmapper.nx1xlab.dev>
- Roadmap: <https://netmapper.nx1xlab.dev/roadmap>

## Questions and ideas

Issues are off in this repository. For questions and ideas, open an issue in
[NX1X/NETMapper](https://github.com/NX1X/NETMapper/issues).

## License

[AGPL-3.0-only](LICENSE), the same license as NETMapper Core.
