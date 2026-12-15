---
published: true
title: The company that guards your secrets just lost its own...
date: 2026-12-15
section: technology
source_name: Fireship (The Code Report)
source_url: https://www.youtube.com/watch?v=JQ9DVTD6fGw
youtube_id: JQ9DVTD6fGw
---
The vault was robbed by its own keyholder. That is the uncomfortable lesson.

Fireship reports that a compromised HashiCorp bot pushed a rogue branch to the Vault repository. Its workflow extracted eight secrets, Fireship says, and repeated the trick across 11 other repositories. Signing credentials and a Terraform registry token were among the material exposed.

HashiCorp later found unauthorised access to its cloud platform and shut HCP Terraform while investigating. Customers were left waiting. Trust, it turns out, is also a dependency. Pin it carefully.