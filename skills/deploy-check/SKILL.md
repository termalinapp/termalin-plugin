---
name: deploy-check
description: Verify a server after a deployment, update or restart, checking that services are up, ports are listening, logs are clean, the site answers, HTTPS is valid and metrics are stable. Use when the user says they just deployed, updated, restarted or migrated something and wants to know it is fine.
---

A deployment is good when the service is up, nothing new is in the error logs, the site answers and the numbers look like before. Check all four, read-only, and report in that order.

1. Services and ports, with `ssh_exec`:
   - no service is in a failed state;
   - the deployed service, or its containers, is running and has not restarted repeatedly since the deploy;
   - the expected ports (the web ports and the app's own port) are listening.
2. Logs since the deploy: warnings and errors in the service's log and the container logs over the last 15 minutes, and the end of the web server's error log.
3. From the outside: request the home page and one real endpoint (a health check or a real page) from the server and look at the response code and time. A normal code with the usual response time is the goal. An error code means step 1 missed something; go back.
4. HTTPS and monitoring:
   - the site's HTTPS expiry date;
   - `server_metrics` for the server over the last two hours: CPU, memory and load should settle within minutes. Memory that keeps climbing after a deploy points to a leak or a missing cache limit; say so.
   - `alerts_list`: nothing new for this server.

Report as a short checklist with ✓ or ✗ per item and one line of evidence each. If anything failed, give the most likely cause and the first rollback or fix step, but do not carry it out without the user's yes. If a migration or build is still running, follow it with `job_status` instead of starting it again.
