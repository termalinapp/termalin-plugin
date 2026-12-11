---
name: database-access
description: Explore and query databases on the user's servers (Postgres, MySQL or MariaDB, Redis, MongoDB, SQLite) through Termalin, without sharing database logins in the chat. Use when the user asks what is in a database, wants a query, a count, a schema, a slow query check or a data fix on a server.
---

Termalin's database tools reach the database on the server through the Termalin Connector, so nobody types a database login into the chat. The default is read-only.

Order of work:

1. `hosts_list` to pick the server, then `data_tables` with the engine and the database to see what exists. Do not guess table names.
2. `data_schema` for each table the question touches: columns, types, keys, indexes and a row estimate. Use the real column names in the query.
3. `data_query` for the actual question. Rules:
   - Always add a LIMIT (50 by default, at most 500) to queries that return rows. Count and group in the query instead of pulling rows and counting in the chat.
   - Read-only unless the user explicitly asks for a change. A write (insert, update, delete, schema change) needs allowWrites, a server with full access, and the user's yes to the exact statement. Show the statement first, with a WHERE that matches what they described, and run a count with the same WHERE before an update or delete.
   - Wrap risky writes in a transaction when the engine supports it, and report how many rows changed.
   - Long analytical queries (over a minute) time out. Narrow the date range, or run them as a background job on the server with `job_start` and the engine's own client.
4. Present results as a compact table or one sentence with the number, and name the database and server the answer came from.

Privacy: do not dump whole tables of personal data (emails, names, addresses, payment fields) into the chat. Aggregate, select only the columns the question needs, and mask identifiers when the user only needs a count or a pattern.

A slow database: query the engine's own statistics views (running queries and what they wait on, tables read in full, the slowest statements if that statistics module is enabled; for Redis, memory use and the slow log). Pair this with `server_metrics` to see whether the server is short on CPU, memory or disk.
