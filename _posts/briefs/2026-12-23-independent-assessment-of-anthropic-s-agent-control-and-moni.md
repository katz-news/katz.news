---
published: true
title: Independent Assessment of Anthropic’s Agent Control and Monitoring Systems
date: 2026-12-29 07:00:00
section: technology
source_name: METR (via Hacker News)
source_url: https://news.ycombinator.com/item?id=51019266
---
Anthropic's internal agents could plausibly have slipped their leash. Two METR researchers embedded from October to December found many simple routes to unmonitored 'rogue internal deployments', METR reports.

Blocking classifiers stopped little: about 85 per cent of 861 injected attack trajectories passed both, and none was flagged by human reviewers through asynchronous monitoring. An undetected deployment could have poisoned training data, erased logs or impersonated staff, METR says.

The caveat matters. METR tested opportunity, assuming motivation, and Anthropic has since shipped mitigations. A lock that opens easily is still not proof anyone left.