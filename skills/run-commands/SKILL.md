---
name: run-commands
description: Run shell commands and edit files on the user's servers through Termalin safely. Use whenever a task needs ssh_exec, ssh_exec_many, job_start, sftp_read or sftp_write, such as updating packages, editing a service's configuration, restarting a service, reading logs or running a script on one or many servers.
---

Termalin runs each command on the user's own server through the Termalin Connector on that machine and records it in the user's activity log. Treat every call as something the user will read later.

## Before running

- Start with `hosts_list`. It gives the server ids, the access level of each server (full access, a list of allowed commands, or read-only) and the owner's note for that server. Follow the note: it is the owner's instruction for this machine.
- If there are no servers, do not improvise. Tell the user to add a server in their Termalin account first, then stop.
- Run as the server's default user unless the user names another. Use administrator rights only when the access level and the user allow it.

## How to run

- One server, a quick command: `ssh_exec`. Keep the output short: ask the command for the last lines or the first lines only, and turn off pagers. A call waits about a minute by default and at most five, and some chat apps stop waiting sooner, so long work goes to `job_start`.
- Anything longer than a minute (builds, migrations, upgrades, large copies): `job_start`, then `job_status` to follow it, and `job_stop` only when the user asks. Tell the user the job id so they can ask about it later.
- The same command on several servers: `ssh_exec_many`, at most ten servers per call, and report per server.
- Files: read with `sftp_read` before writing with `sftp_write`; never overwrite a file you have not seen. Before changing a service's configuration, keep a dated copy of the file next to it, write the change, run the service's own syntax check, and reload the service only if the user asked for that.

## Ask first

Get an explicit yes for the exact step before anything destructive or hard to undo:

- deleting folders or many files, wiping or formatting a disk, dropping a database or a table;
- rebooting or shutting down the server;
- firewall changes that could lock the user out;
- removing software that a running site or app needs;
- changing how the server accepts remote logins, or touching the Termalin Connector's own service.

## Keep private values out of the chat

Do not print private values into the conversation, whether they sit in files, in command output or in logs. If a task needs one, ask the user to set it on the server themselves.

## Other habits

- Programs that wait for input (editors, pagers, live monitors, confirmation prompts) hang the call. Use their batch or non-interactive mode, or answer the prompt in the command itself.
- Do not guess paths or service names. List what exists first, then act on what you found.

## After running

Say what ran, on which server, the exit code and the part of the output that matters. If a command failed, show the error and suggest the next step. Do not simply retry it with more privileges or a force option.
