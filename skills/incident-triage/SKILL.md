---
name: incident-triage
description: Work through a server alert or outage step by step, for a full disk, high load, a service that is down, out-of-memory kills, HTTPS about to expire or a server that went offline. Use when the user pastes an alert, says something is down or slow, or asks why a server misbehaves.
---

Triage in a fixed order, read-only first, and stop to ask before any change.

## 1. Frame it

- Which server? Resolve the name with `hosts_list`. If the alert came from Termalin, `alerts_list` has its current state and when it started.
- Pull `server_metrics` for that server over the last 24 hours to see the trend: a disk that fills steadily and a disk that jumped are different problems.

## 2. Look, without changing anything

Use `ssh_exec` with commands that only read:

- Full disk: how full each mount is, then which folders are largest (logs, container images and volumes, home folders, temp files), and how much the system journal takes.
- Memory: free memory, the processes using the most memory, and whether the kernel log shows processes killed for lack of memory.
- Load: the load average, the busiest processes, and disk wait if slow storage is suspected.
- A service is down: its status, its last hundred log lines, and which ports are actually listening.
- Termalin says the server is offline but the user says it is up: the Termalin Connector itself may have stopped. Ask the user to look at the machine.
- HTTPS about to expire: the expiry date, and whether an automatic renewal is scheduled.
- A slow website: the response code and time from the server itself, then the web server's and the app's error logs.

Keep output short by asking for the last lines only. Anything that may take longer than a minute goes through `job_start` and `job_status`, not `ssh_exec`.

## 3. Explain

Give one paragraph: what is wrong, the evidence (numbers, log lines) and the likely cause. Then a numbered plan. The first step is the least destructive thing that stops the damage (rotate or trim logs, clear a cache, restart one service); the real fix comes after it.

## 4. Fix only with consent

Do not restart services, delete files, stop processes or change configuration until the user says yes to that specific step. When freeing space, prefer limits and cleanups the system offers (trimming the journal to a size, clearing the package cache, removing unused container images) over deleting files by hand. After each change, check the number that raised the alert again and say whether it recovered.

Follow the server's access level and the owner's note that Termalin shows. On a read-only server you cannot apply a fix: say so instead of trying.
