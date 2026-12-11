---
name: backups
description: Check, set up and run encrypted backups of the user's servers through Termalin, covering folders and Postgres or MySQL databases, on a schedule or right now. Use when the user asks whether a server is backed up, wants a backup before a risky change, wants to back up a site or database, or asks why last night's backup failed.
---

Termalin backs up a server through its Termalin Connector into encrypted archives. Only the owner can decrypt them, so you can check, propose and run backups, while restoring and confirming new jobs happen in the owner's Termalin account.

## See what exists

Call `backup_list` with the server from `hosts_list`. It shows each job (folders, databases, schedule, copies kept, storage), its recent archives (time, size, success or error), drafts waiting for the owner's confirmation, and the storages the owner set up.

Report in a few lines: is there a working job, when was the last good archive, how big it was, and whether anything is failing. A job whose last run failed is the headline.

## Set up a job

1. Find what matters on the server before proposing anything, with read-only `ssh_exec`: the web roots, the app folders, the system configuration folder, and any database servers or database containers that are running.
2. Call `backup_job_create` with:
   - paths: absolute folders, plus excludes for dependency folders, logs and caches;
   - databases: the engine (postgres or mysql), the database name or none for all, and the container name when it runs in a container;
   - schedule (daily by default, the hour in UTC), how many copies to keep (seven by default), and the destination (one of the owner's storages, or Termalin storage by default).
3. It is saved as a draft and nothing runs yet. Give the user the confirmation link from the result and say plainly what the job will back up and how often. Only the owner can confirm it. Drafts expire after seven days.

Database dumps run on the server and connect the way the database already allows there, through its local socket or its container. Never ask for a database login in the chat and never put one into the job.

## Back up now

- Before a migration, an upgrade, a configuration rewrite or a bulk delete, call `backup_create` with a label saying why ("before upgrading Postgres 15 to 16"). It waits about a minute; a longer backup keeps running and appears in `backup_list`.
- It needs a confirmed job. If there is only a draft, the owner confirms it first; if there is none, propose one.
- The number of copies kept applies: when the limit is reached the oldest archive is removed. Say so if the user cares about an old copy.

## Restore

Archives are decrypted by the owner in their Termalin account or the Termalin desktop app (Backups, then the archive, then Decrypt and save). Point the user there; do not try to restore by unpacking files on the server yourself.

## When a backup fails

Read the error in `backup_list`, then check the cause read-only: free disk space, whether the database is up, whether the container name still matches, the storage quota. Suggest the fix, and change the job only with the user's yes.
