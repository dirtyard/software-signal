---
layout: issue
title: "Software Signal | December 7, 2026 (test edition)"
date: 2026-12-07 00:00:00 -0800
---

Coverage: November 30–December 7, 2026 · Special Monday test edition.

### Security and the web

- **[NSA accelerates the transition to post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)**: The agency urges national security system operators to inventory cryptographic dependencies and accelerate migration after privately disclosed discoveries affecting existing cryptography. The underlying findings are not public; the advisory is not proof that all elliptic-curve cryptography is broken.
- **[Chrome plans to distrust P-256 certificate authority keys](https://blog.google/security/keeping-https-connections-safe-in-chrome/)**: Google intends to stop trusting certificate chains using ECDSA P-256 CA keys on March 15, 2027. Website operators with affected chains should coordinate replacements with their certificate or hosting providers.
- **[WireGuard's next protocol version](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html)**: Maintainer Jason Donenfeld discusses work toward WireGuard v2 and the difficulty of retaining its simplicity with post-quantum primitives. This is early design work, not a released protocol.
- **[GitHub requires expiring user tokens for new apps](https://blog.github.com/changelog/2026-12-04-require-expiring-user-tokens-for-new-github-apps-and-oauth-apps-ga-ga/)**: From January 5, 2027, newly registered GitHub Apps and OAuth apps must use expiring user access tokens. New integrations should implement token refresh rather than rely on indefinite credentials.

### Languages and developer tools

- **[Astral releases ty 1.0](https://astral.sh/blog/ty-1.0)**: The Rust-based Python type checker and language server reaches stability, joining uv and Ruff in Astral's production-ready toolchain. Its incremental architecture targets fast feedback in large Python projects.
- **[TypeScript 7.1 release candidate](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/)**: The RC adds content mappers for embedded languages, a new tooling API and experimental WebAssembly support. The team's benchmarks also report substantially lower memory use than 7.0 across several large projects.
- **[TinyGo 0.45.0](https://github.com/tinygo-org/tinygo/releases/tag/v0.45.0)**: Expanded reflection and operating-system support narrow compatibility gaps with standard Go. This matters for projects targeting WebAssembly and embedded environments where TinyGo's smaller binaries are useful.
- **[NixOS 26.11 is available](https://nixos.org/blog/announcements/2026/nixos-2611/)**: The distribution and Nixpkgs package set receive their next major release, with maintenance through June 2027. Security support for 26.05 ends December 31.

### Data and infrastructure

- **[AWS previews DuckDB-powered Athena](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/)**: AWS is bringing DuckDB to serverless distributed analytics, with Apache Arrow streaming and Iceberg v3 support. A local DuckDB extension allows developers to prototype queries locally and execute them remotely at larger scale.
- **[Datadog open-sources PG Proxy](https://www.datadoghq.com/blog/open-source-pg-proxy/)**: Datadog describes its Go-based PostgreSQL proxy, which combines connection pooling, routing, authentication integration and telemetry. The engineering write-up is particularly useful for teams coordinating database migrations without redeploying applications.
- **[Aurora PostgreSQL previews database branching](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/)**: AWS introduces isolated database branches for development and testing, in preview for PostgreSQL-compatible versions 17 and later. The feature makes database-backed preview environments a more practical workflow.
- **[S3 can now read incomplete multipart uploads](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-supports-reading-parts-multipart-uploads/)** (November 29): A new API and event notification allow consumers to process individual uploaded parts before the full object is complete. This changes pipeline design for large media and data ingestion workloads.

### Open protocols and engineering practice

- **[AT Protocol's Spaces enters public beta](https://atproto.com/blog/the-spaces-public-beta-is-now-live)**: Spaces adds permissioned data and shared contexts to a protocol previously centered on public social data. Developers can now experiment with interoperable private groups and collaborative applications using existing accounts.
- **[Subminute CI](https://engineering.moab.com/posts/subminute-ci/)**: Moab's engineers detail how they reduced CI duration through test balancing, process forking, persistent caches, parallel jobs and removing redundant work. The useful lesson is in the combined optimizations rather than a single tool.
- **[An operating system without threads](https://www.timdbg.com/posts/dbgos-actor-model/)**: An experimental Rust operating system builds concurrency around isolated actors, typed messages and nonblocking handlers. The design explores how eliminating shared mutable state can enable lock-free concurrency and live module replacement.
- **[Intellectual debt after generative AI](https://www.noemamag.com/intellectual-debt-after-generative-ai/)**: An essay examines the gap between producing useful artifacts and understanding them. The distinction is relevant to engineering teams adopting code generation faster than they can build shared knowledge of their systems.
