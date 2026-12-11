---
name: internal-sites
description: Open a web app that runs only inside a server, such as Grafana, Portainer, an admin panel, a development server or a router page, from the user's Termalin account, without opening ports or exposing it to the internet. Use when the user wants to see or reach an internal dashboard, admin page or local web service on their server.
---

Termalin can add a web service that runs inside a server to the owner's Termalin account as an "internal site". The owner opens it while signed in to Termalin, through the server's Termalin Connector. Nothing is published to the internet and no port is opened on the server.

## Find the service

If the user does not know the port, look read-only on the server with `ssh_exec`: the listening ports and the process behind each, the published ports of running containers, and whether the service answers over plain HTTP or HTTPS.

Common ports: Grafana 3000, Portainer 9000 or 9443, Prometheus 9090, Netdata 19999, pgAdmin 5050, Jupyter 8888, Uptime Kuma 3001.

## Add it

Call `web_link_create` with:

- server: the server whose Connector reaches the site (from `hosts_list`);
- target: the address and port as seen from that server, for example the local address with port 3000, or another machine on the same private network, optionally with a path to land on;
- https_inside: true if the service itself speaks HTTPS;
- name: a short name for the owner's list, such as "Grafana".

Only private addresses are accepted. If the same address and port already have a site, that one is returned (reused) with an open link for the path you gave. To send the user to another page of the same app, call `web_link_create` again with that path instead of creating a duplicate.

Give the user the open link from the result: it signs them in to Termalin and opens the site. The bare site address does not work until it is opened from the account, so do not hand that out on its own.

## Manage

- `web_link_list` shows the owner's sites, who added them and how many people each is shared with.
- `web_link_update` renames a site or points it at a new port or start page when the app moved; it keeps the address and the sharing.
- `web_link_delete` removes a site; it stops working at once for everyone it was shared with. Ask first if it is shared.
- There is a limit per account. When it is reached, suggest removing an unused site.

## What you cannot do

You do not open or read the site, and you cannot share it. Sharing with colleagues is done by the owner in their account. If the site has its own sign-in, the user signs in themselves.

If the site does not load, check on the server that the service is running and listening on that address, and whether it expects HTTPS or a base path.
