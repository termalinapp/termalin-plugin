---
name: server-setup
description: Set up a fresh Linux server or VPS through Termalin, including updates, a non-root admin user, remote login hardening, a firewall, swap, the time zone, Docker and a web server with HTTPS. Use when the user just got a new server and asks to prepare it, harden it, or put a typical stack on it.
---

Set up a new server in small, checked steps. The server is reached through its Termalin Connector, so firewall and remote login changes do not cut you off, but they can lock out the user's own terminal clients. Be careful with those.

## First look

Before changing anything, check with one read-only `ssh_exec`: the operating system and version, the CPU architecture and core count, memory, free disk space, whether swap exists, the time zone, and which ports are listening.

Then show the user a short plan with the steps below that apply, and get a yes. Skip what is already done.

## Steps

1. Updates. Use `job_start` with the system package manager's full upgrade in non-interactive mode, then `job_status`. See the security-updates skill if a reboot is needed.
2. An admin user instead of working as root. Ask for the user name, create the user and give it administrator rights the way the distribution does it. The user signs in to it with their own login method and sets anything private for it in their own terminal, not through the chat.
3. Remote logins. Before turning off root logins and typed-in logins, make sure the user can already sign in as the new user another way; ask them to confirm. Then put the hardening in a separate drop-in file for the login service, run that service's syntax check, and reload it. Do not change the port unless asked, and do not touch the Termalin Connector's own login arrangement.
4. Firewall. Use the distribution's usual firewall. Allow remote logins and the ports the user names (usually the web ports) first, then turn it on, and show the rules.
5. Swap on small servers without one: a swap file of one or two gigabytes that persists across reboots.
6. Time zone and time sync, if the user cares.
7. Automatic security updates, if the user wants them, with the distribution's standard tool for that.
8. A stack on request: Docker from its official repository (with `job_start`), a web server such as nginx or Caddy, and free HTTPS certificates once a domain already points to the server (check the DNS first).

Run long steps with `job_start`. Before each configuration change keep a copy of the file, and after it run the service's syntax check before reloading.

## Then

- Suggest turning on Termalin monitoring for the server (alerts on disk, memory and failed services) and a backup job (the backups skill).
- Finish with a short summary: what was done, the user name created, the open ports, and what is left for the user (for example DNS records).
