---
published: true
title: Is buffer overflow detection already clean in Qwen3-32B?
date: 2026-12-29 07:00:00
section: technology
source_name: Hacker News (front page)
source_url: https://news.ycombinator.com/item?id=51066798
---
Qwen3-32B already carries a compact alarm for buffer overflows. In short synthetic C programmes, 56 middle-layer neurons carried much of the detection verdict, the author reports.

Switching them off removed about two-thirds of that verdict in sampled programmes. Doubling their output improved ranking of vulnerable code and, in authored tasks, safer completion.

The caveat is scale. One model, tiny programmes, uneven transfer. Still, the alarm is surprisingly legible, like a smoke detector found inside a cathedral organ.