---
title: "Cross-Host Peers & General Agent Roles"
summary: "Pair trusted peer hosts with /peers and understand how Aesy and Aeco divide responsibilities."
slug: "peers"
num: "05"
order: 50
---

Aegyce OS 1.0 ships with two built-in general agents covering single-host and multi-host workflows:

- **Aesy**: Local single-host general agent handling daily analysis, formal document drafting, read-only system checks, web research, guided system configuration, and workspace coding.
- **Aeco**: Cross-host collaboration agent coordinating delegated tasks across `/peers` nodes under mutual TLS authentication and explicit local authorization.
