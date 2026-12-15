---
published: true
title: Theta. The first foundation model of neural networks
date: 2026-12-15
section: technology
source_name: "Hacker News (front page); linked article: Weight Space Labs"
source_url: https://news.ycombinator.com/item?id=50823377
---
<!-- Write a 50–100 word summary in our own words. Never copy the original text. -->

The next foundation model may study models, not text. Theta learns from neural network weights themselves.

Weight Space Labs says its 3-billion-parameter model was trained on 50,000 curated open-weight networks. It encodes a network into a compact latent space and decodes it back into working weights.

The early results are the point. According to the team, a model's nearest neighbour in that space shares its domain 94 per cent of the time. A compressed ResNet-50 recovered to 67.4 per cent ImageNet top-1 accuracy after ten refinement steps, against 76.3 per cent for the original.