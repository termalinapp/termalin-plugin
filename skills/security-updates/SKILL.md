---
name: security-updates
description: Find and apply pending updates and fix known vulnerabilities (CVEs) on the user's servers through Termalin. Use when the user asks what needs updating, whether servers are patched, about a specific CVE, about a pending reboot, or wants to update packages on one or many servers.
---

Termalin checks every server hourly for pending updates and daily for known vulnerabilities in the software on it. Read that first, and apply updates only after the user agrees to a plan.

## Look

Call `updates_list`: with no arguments for all servers, with a host for one server, with a tag for a group (for example "prod"), or with a CVE id to answer "which servers have this CVE".

It returns, per server: the number of updates and of security updates, the security packages with their target versions, whether a reboot is requested, whether a newer kernel is waiting for a reboot, how old the package lists are, and CVEs with their severity, the fixed version and whether the flaw is known to be exploited. It covers Linux, Windows and macOS, running containers and application dependencies.

Report the most urgent first: known-exploited CVEs, then critical and high severity, then pending reboots and stale package lists. Name the package and the fixed version, and keep the rest to counts.

## Plan

Before updating, write a short plan per server and get a yes:

- what will be updated (security fixes only, or everything);
- whether a service restarts or the server needs a reboot, and roughly when;
- for production, one server first, then the rest.

Offer a backup first on servers with data (the backups skill, `backup_create` with a label). A CVE in a container image or an app dependency is fixed by rebuilding or upgrading that app, not by the system's package manager; say so.

## Apply

Updates take minutes, so always use `job_start`, never a single `ssh_exec`, and follow it with `job_status`. Use the system's own package manager in its non-interactive mode, so that no question can stop the job halfway. Refresh the package lists first, then upgrade either everything or only the security fixes, as agreed. On Windows, use the Windows Update tools that are already present on the server, or ask the user to run Windows Update themselves.

## Reboot

Never reboot without an explicit yes for that server. After a reboot, wait until the server is back in `hosts_list`, then check that no service failed, or use the deploy-check skill.

## Finish

Call `updates_list` again for the same servers and report what is left. The hourly check may lag behind, so mention when the package lists were last read.
