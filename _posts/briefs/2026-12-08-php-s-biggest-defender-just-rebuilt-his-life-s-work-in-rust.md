---
published: true
title: PHP's biggest defender just rebuilt his life's work in Rust...
date: 2026-12-08
section: technology
source_name: Fireship (The Code Report)
source_url: https://www.youtube.com/watch?v=ICptdNWO4S0
youtube_id: ICptdNWO4S0
---
Laravel is not being abandoned, but rather rebuilt in Rust by its own creator. Taylor Otwell spent 15 years defending PHP, Fireship reports, then spent two months building Laravel Rust with AI agents. The result compiles to a single binary and uses Rust's Axum and Tokio libraries.

Otwell's benchmarks, cited by Fireship, put it at 1,774 requests per second against 97 for the PHP version. That is roughly 18 times the throughput, with about an eighth of the memory. The compiler is stricter and builds are slower.

The deeper change is authorship. Rust's verbosity matters less when agents write much of the code. PHP's defender has not defected. He has simply brought a compiler to the argument.