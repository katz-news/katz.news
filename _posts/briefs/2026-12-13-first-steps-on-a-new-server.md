---
published: true
title: First Steps on a New Server
date: 2026-05-19
section: education
source_name: Hacker News (front page)
source_url: https://news.ycombinator.com/item?id=50876802
---
A new server is mostly a list of ways to lock yourself out. David Álvarez Rosa's checklist is how not to.

Start boring. He favours a clean Debian install, one large root partition, generous swap and DNS records for both IPv4 and IPv6. Hardware, he argues, barely matters.

Then secure the doors. Change the root password, create a sudo user, install SSH keys and disable password login for root. Add a firewall, automatic security updates and fail2ban.

Only then install nginx and HTTPS. The glamorous part comes last, which is precisely the point.