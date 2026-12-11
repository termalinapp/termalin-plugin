# Termalin plugin

Manage your own Linux servers from a conversation with Claude: run commands over SSH, read and write files over SFTP, query databases, and watch server health and alerts through the Termalin connector, without pasting an SSH key into the chat.

This plugin is ten skills that teach Claude how to use the Termalin connector well. The connector itself is a separate entry in the Claude directory; the plugin runs nothing and connects to nothing on its own.

| Skill | What it does |
| --- | --- |
| server-health | Answers "how are my servers doing" from Termalin's monitoring data (CPU, memory, disk, load, failed services, certificates, alerts) before running anything. |
| incident-triage | Works through an alert or outage step by step, read-only first, and asks before any fix. |
| run-commands | The rules for running commands and editing files safely: short output, background jobs for long tasks, a copy before changing a config, nothing private in the chat, nothing destructive without a yes. |
| deploy-check | Checks a server after a release: services, ports, logs, the site's response, certificate, metrics. |
| database-access | Explores and queries Postgres, MySQL or MariaDB, Redis, MongoDB and SQLite on a server, read-only by default. |
| backups | Checks that a server is backed up, proposes an encrypted backup job for folders and databases (the owner confirms it), and backs up right before a risky change. |
| security-updates | Lists pending updates and known vulnerabilities, plans the update with you, runs it in the background and checks what is left. |
| server-setup | Prepares a fresh server step by step: updates, a separate admin user, SSH, firewall, swap, Docker, a web server with a certificate. |
| internal-sites | Opens Grafana, Portainer or another internal web service from your Termalin account, without opening a port. |
| remote-desktop | Works on Windows, Linux or Mac desktops you open for AI: screenshot, click, type, one step at a time. |

## Use it

1. Create a Termalin account and add a server to it with a Termalin Connector. The Connector is part of Pro; a new account gets a 14-day Pro trial, no card needed.
2. Connect the Termalin connector from the Claude directory and approve access. Then add this plugin.
3. Ask Claude: "Are all my servers online?", "Check disk space on prod", "Read the web server's error log and explain the errors", "What's in the orders table?", "I just released the API, is it fine?".

Each connection has a policy you set in your Termalin account (full access, a list of allowed commands, or read-only), a note that tells Claude what to be careful with on that server, and a record of every command. You can disconnect Claude from your Termalin account at any time.

## Data

The plugin itself stores nothing, runs no code on your machine and declares no server of its own. Everything happens through the Termalin connector you connect yourself: the commands, file contents and query results Claude asks for travel from your server through its Termalin Connector to Termalin and back to the chat. The privacy policy and terms are published by Termalin.
