---
name: server-health
description: Answer "how are my servers doing", "is everything up", "anything wrong with prod" from Termalin's monitoring data. Use when the user asks about server status, load, disk, memory, uptime or alerts, before running any command on a server.
---

Answer health questions from the data Termalin already collects, not by running commands.

1. Call `alerts_list` first. Open alerts are the headline: say what is wrong, on which server and since when.
2. Call `server_metrics` (no host for all servers, six hours by default; set hours when the user names a period). It returns, per server, CPU, load, memory, disk per mount, failed services, listening ports, how long until the site's HTTPS expires, and whether the server is offline.
3. If the user asks about one server, take its name or id from `hosts_list`.

How to report:

- Lead with problems: offline servers, disks over 85 %, memory under 10 % free, load above the number of cores, failed services, HTTPS expiring within 14 days. If there are none, say so in one line and give the numbers in a compact table (server, CPU, load, memory, fullest disk).
- Compare with the previous window when the data has it: "the main disk grew 3 GB in 6 hours" matters more than the current percentage.
- Metrics come from the Termalin Connector on each server. A server that reports nothing is either offline or has monitoring turned off in Termalin. Say which; do not guess.
- Only after reporting, offer the next step. If the user wants to dig in, use the incident-triage skill or a read-only `ssh_exec` that only looks (disk use, free memory, failed services, recent errors in the system log) and never changes anything.

If `server_metrics` says monitoring is off or has no data, tell the user to turn on monitoring for that server in their Termalin account. Alerts only work when monitoring is on.
