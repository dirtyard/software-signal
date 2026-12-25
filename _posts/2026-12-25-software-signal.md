---
layout: issue
title: "Software Signal | December 25, 2026"
date: 2026-12-25 08:00:00 -0800
---

Coverage: December 18–25, 2026, with a few worthwhile articles missed last week.

### Languages, platforms and developer tools

- **[Rust 1.101 brings per-function optimization controls](https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/)** (Dec. 24): The compiler now takes function-level hints for size, speed or no optimization, while Cargo gains configurable default profiles and path trimming for more reproducible builds. Cargo also defaults to the system Git executable when available.
- **[Python's stable ABI for free-threaded builds](https://blog.python.org/2026/12/abi3t/)** (Dec. 14; missed last week): Petr Viktorin explains how Python 3.15's new `abi3t` lets compatible extension wheels work with both regular and free-threaded CPython. Adopting it can require native extension source changes, particularly for custom types.
- **[Nitro v3 is stable](https://github.com/nitrojs/nitro/releases/tag/v3.0.26122300)** (Dec. 23): The JavaScript server framework offers a shared deployment layer across Node.js, edge runtimes and other platforms; the stable release also improves static serving and runtime configuration.
- **[Distrobox 2.0 moves from shell to Go](https://github.com/89luca89/distrobox/releases/tag/2.0.0)** (Dec. 25): The host-integrated Linux container tool consolidates its commands into a single binary, keeps its existing CLI and manifest interfaces, and provides migration tooling for v1 containers. Its container-management abstractions can also be used as a Go library.
- **[crates.io is changing version-listing APIs](https://blog.rust-lang.org/2026/12/18/crates-io-api-crate-versions/)** (Dec. 18): Starting February 1, the registry will omit version lists from default crate responses and paginate the versions endpoint. Registry clients need to follow pagination or use the sparse index; Cargo itself is unaffected.
- **[How the Chrome team built its 2026 CSS showcase](https://developer.chrome.com/blog/css-wrapped-2026-case-study)** (Dec. 21): A practical walkthrough of progressive enhancement, a manifest-driven static site and automated generation of demo video fallbacks. The accompanying showcase catalogues 33 browser UI features with compatibility information.

### Systems, data and engineering practice

- **[A unified read path for diskless Kafka](https://aiven.io/blog/consolidated-diskless-topics-unifying-tiered-storage-with-diskless-kafka)** (Dec. 22): Aiven describes how its brokers consolidate object-store write-ahead logs into conventional tiered segments in the background. Consumers see a continuous offset space while historical replay avoids scattered object reads.
- **[Replacing a live Paxos quorum without losing commits](https://www.databricks.com/blog/how-we-swap-paxos-quorum-behind-every-lakebase-postgres-commit)** (Dec. 17; missed last week): Lakebase uses versioned membership and joint quorums to replace storage nodes while databases continue serving writes. The article explains the catch-up barrier and how interrupted migrations can resume safely.
- **[Finding a slow SQLite query with OpenTelemetry](https://simonwillison.net/2026/Dec/22/opentelemetry-traces/)** (Dec. 22): Alex Garcia traces a dashboard request against seven million flight records, identifies the expensive query and adds indexes before measuring the same operation again. The demonstration uses an open-source trace viewer that runs locally within Datasette.
- **[How Vercel traced slow builds to a Linux kernel regression](https://vercel.com/blog/patching-the-linux-kernel-for-99-faster-build-cache-initialization)** (Dec. 16; missed last week): An unnecessary filesystem flush during loop-device setup delayed mounting cached build images. Vercel's patch, queued for Linux 7.5 and marked for stable backports, cut initialization time by an average of 2.3 seconds in its production measurements.
- **[Hex rebuilds its analytical execution engine with embedded DuckDB](https://duckdb.org/2026/12/23/hex-agent-infrastructure)** (Dec. 23): Its Rust coordinator runs independent steps in parallel, exchanges intermediate results via Arrow and only starts Python for steps that require it. The account illustrates how embedded query engines can replace unnecessary data movement and avoid building a database service from scratch.

### Security and the software supply chain

- **[W3C's public HTML validator exposed internal infrastructure](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/)** (Dec. 21): The standards organization disclosed unauthorized access to internal systems following a vulnerability in its Nu HTML Checker. It describes how excessive network reach and broad credentials increased the impact, and is rebuilding and isolating affected services.
- **[Compromised PyMilvus releases target developer credentials](https://milvus.io/blog/pymilvus-3-0-6-security-advisory.md)** (Dec. 24): Two Python SDK releases were published through a compromised CI account; the project found no evidence of successful data transmission. It recommends upgrading affected installations to 3.0.7, rebuilding environments and rotating credentials if the compromised code may have run.
- **[Anthropic publishes early OSS Scanner results](https://www.anthropic.com/research/oss-scanner-dec-2026)** (Dec. 22): The company reports 85,077 findings sent to maintainers by December 15, of which 25% had been patched, including 36% of those it rated high or critical. These are vendor-reported results from opt-in projects, and they highlight the human remediation work still required even when detection scales.

### Open source and the changing economics of software

- **[OpenSSL receives funding to clear its issue backlog](https://openssl.foundation/news/open-technology-fund-awards-openssl-foundation-304-560-to-clear-its-historic-issue-backlog)** (Dec. 21): A $304,560 grant from the Open Technology Fund supports two years of triage, fixing long-standing issues and improving documentation. The aim is to keep the engineering queue manageable rather than fund new features alone.
- **[Feldera's year-end account of building versus buying software](https://www.feldera.com/blog/software-engineering-in-2026)** (Dec. 23): Its engineering co-founder describes replacing a $7,000/year dashboard subscription with a small dedicated Rust service and designers shipping changes directly. It is a concrete, though company-specific, perspective on how coding agents may change software economics and where testing, specifications and specialist tools remain valuable.
