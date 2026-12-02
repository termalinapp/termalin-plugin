# Termalin plugin

Manage your own Linux servers from a conversation with Claude, ChatGPT, Cursor, Kiro, Grok Build, Gemini CLI or Antigravity: run commands over SSH, read and write files over SFTP, query databases, and watch server health and alerts — through the [Termalin](https://termal.in) connector, without pasting an SSH key or a password into the chat.

This plugin is ten skills that teach Claude how to use the Termalin connector well. The connector itself is a separate entry in the Claude directory ([Termalin](https://claude.ai/directory/termalin)); the plugin runs nothing and connects to nothing on its own.

| Skill | What it does |
| --- | --- |
| `server-health` | Answers "how are my servers doing" from Termalin's monitoring data (CPU, memory, disk, load, failed services, certificates, alerts) before running anything. |
| `incident-triage` | Works through an alert or outage step by step, read-only first, and asks before any fix. |
| `run-commands` | The rules for running commands and editing files safely: bounded output, background jobs for long tasks, backups before config edits, no secrets in the chat, no destructive commands without a yes. |
| `deploy-check` | Verifies a server after a deployment: services, ports, logs, external response, certificate, metrics. |
| `database-access` | Explores and queries Postgres, MySQL/MariaDB, Redis, MongoDB and SQLite on a server, read-only by default. |
| `backups` | Checks that a server is backed up, proposes an encrypted backup job for folders and databases (the owner confirms it), and backs up right before a risky change. |
| `security-updates` | Lists pending updates and known vulnerabilities (CVEs), plans the update with you, installs it as a background job and checks what is left. |
| `server-setup` | Prepares a fresh VPS step by step: updates, a sudo user, SSH settings, firewall, swap, Docker, HTTPS. |
| `internal-sites` | Opens Grafana, Portainer or any service on localhost from your Termalin account, without opening a port. |
| `remote-desktop` | Works on Windows (RDP) and Linux or Mac (VNC) desktops you open for AI: screenshot, click, type, one step at a time, never typing passwords. |

## Use it

1. Sign in at [termal.in](https://termal.in/account) and install a Connector on a server (one command, no inbound port). The Connector is part of Pro; a new account gets a 14-day Pro trial, no card needed.
2. Connect the Termalin connector from the Claude directory ([claude.ai/directory/termalin](https://claude.ai/directory/termalin)) and approve access on the consent screen. Then add this plugin.
3. Ask Claude: "Are all my servers online?", "Check disk space on prod", "Tail the nginx error log and explain the errors", "What's in the orders table?", "I just deployed the API, is it fine?".

Each connection has a policy you set in your Termalin account (full access, an allowlist of commands, or read-only), a note that tells Claude what to be careful with on that server, and a full audit trail of every command. You can disconnect Claude from your account page at any time.

## Other agents

The repository's main branch carries the manifests for other plugin formats (ChatGPT, Cursor, Kiro, Gemini CLI, Antigravity, Grok Build). This `claude-directory` branch holds only the Claude plugin: the skills, because the Claude directory lists the Termalin connector separately and that connector is the only server these skills use.

## Data

The plugin itself stores nothing, runs no code on your machine and declares no server of its own; everything below happens through the Termalin connector you connect yourself. The commands, file contents and query results Claude requests travel from your server through its Termalin Connector to `termal.in` and back to the chat. Access is granted through OAuth from your Termalin account; each command is authenticated with a short-lived certificate issued by Termalin's SSH CA. See the [privacy policy](https://termal.in/privacy) and [terms](https://termal.in/terms).

## Works with

The Termalin desktop app (Windows, macOS, Linux), the iOS app and the web cabinet — none of them needs to be open for the plugin to work. Support: [termal.in/support](https://termal.in/support) · support@termal.in
