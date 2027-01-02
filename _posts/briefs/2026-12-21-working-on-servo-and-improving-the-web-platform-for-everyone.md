---
published: true
title: Working on Servo and improving the web platform for everyone
date: 2026-12-22 07:00:00
section: technology
source_name: Hacker News (front page)
source_url: https://news.ycombinator.com/item?id=50988234
---
<!-- Write a 50–100 word summary in our own words. Never copy the original text. -->

Servo was slow because it obeyed the rules. Igalia found its browser engine redoing layout and scrolling whenever a page called focus() on an element already focused, exactly as the HTML specification required.

Other browsers quietly skipped the pointless work. So Igalia changed Servo, added tests, and fixed the specification to describe reality. The author says one benchmark suite then ran 54% faster.

A side quest fixed a WebKit scrolling bug too. New engines, it turns out, are excellent proofreaders.