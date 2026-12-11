---
layout: issue
title: "Software Signal | December 11, 2026"
date: 2026-12-11 08:00:00 -0800
---

Coverage: December 4–11, 2026.

### Engineering practice

- **[How Cloudflare’s Git hosting reached 40 million repositories](https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/)** (Dec. 10): Cloudflare streams Git objects into SQLite in batches and hides them from readers until the push completes. It's a practical example of bounding memory without exposing a half-written repository.
- **[Netflix measures ad exposure, not just eligibility](https://netflixtechblog.com/to-catch-an-uplift-measuring-the-impact-of-ads-on-netflix-b5f3e838b56d)** (Dec. 7): Netflix runs the real ad auction for control users, serves the runner-up when the test ad wins, and logs the would-be exposure. It’s a useful design when assignment to treatment does not guarantee exposure.
- **[Postgres major upgrades via a read replica](https://planetscale.com/blog/introducing-postgres-major-version-upgrades)** (Dec. 10): PlanetScale upgrades a detached replica, catches it up via logical replication, then cuts over after the new cluster has replicas and a backup.
- **[Inside the Intel 8087's logarithm microcode](https://www.righto.com/2026/12/intel-8087-logarithm-microcode.html)** (technical reading): Ken Shirriff uses die photographs and microcode to show how shift-and-add arithmetic and a rational approximation fit the chip's hardware budget.

### Developer tools and releases

- **[Firefox 162 adds streaming request uploads](https://www.firefox.com/en-US/firefox/162.0/releasenotes/)** (Dec. 8): Firefox can now send a Fetch request body incrementally from a `ReadableStream`. Web apps can start uploading without buffering the entire body first.

- **[SQLite 3.55.0](https://www.sqlite.org/releaselog/3_55_0.html)** (Dec. 7): SQLite adds conditional CLI scripting and a test runner, and ships roughly 10,000 lines of tests written as CLI scripts. The release also expands integrity checking.
- **[Zed's Rust UI toolkit gets a standalone home](https://zed.dev/blog/gpui-own-repository)** (Dec. 9): GPUI now has its own Apache-2.0 repository, docs and crates.io release. Zed and Delta use it as an external dependency.
- **[Bluefin rebuilt from source on GNOME OS](https://docs.projectbluefin.io/blog/welcome-to-the-all-new-bluefin/)** (Dec. 8): The next Bluefin is in beta, built from source on GNOME OS instead of inheriting its former Fedora base. The project explains what it takes to maintain its own OS images.
- **[Node.js December security releases](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)** (Dec. 9): The project issued a coordinated update for the 22.x, 24.x and 26.x lines. Check the runtime pinned in containers and CI, not just local installs.

### Industry and open source

- **[LibreOffice downloads and donations rise](https://blog.documentfoundation.org/blog/2026/12/07/record-number-of-downloads-and-donations-for-libreoffice/)** (Dec. 7): The Document Foundation reports year-over-year gains of 61.6% in downloads and 71.4% in donation transactions for September–November. Downloads aren't active users, but the figures show movement in both distribution and funding.
- **[Godot Foundation takes ownership of console porting tools](https://godotengine.org/article/godot-foundation-receives-donation-of-console-porting-technology-from-w4-games/)** (Dec. 4): W4 Games donated source, tools and infrastructure. Godot plans to offer access free of charge in 2027, but developers still need the console manufacturer's license.
- **[Stripe previews software provisioning inside Claude Duet](https://stripe.com/blog/launch-and-grow-your-business-faster-with-stripe-in-claude-duet)** (Dec. 10): The agent can discover and create accounts with supported vendors, with approval for paid purchases. The change is that the interface can mediate buying software, not just using it.
- **[Cloudflare will withdraw its public DNS resolver from Belgium](https://blog.cloudflare.com/1111-withdrawal-from-belgium/)** (Dec. 10): Cloudflare says it will stop offering 1.1.1.1 to users in Belgium on January 2 after a court order. It's a concrete case of a legal decision changing access to internet infrastructure.

### Security, privacy and evaluation

- **[Microsoft ships an emergency IIS security update](https://techcommunity.microsoft.com/blog/azurenetworksecurityblog/addressing-cve-2026-105519-upgrade-guidance-and-azure-waf-mitigations/4581166)** (Dec. 10): Microsoft issued an out-of-band Windows patch for a critical vulnerability affecting IIS. It is separate from the December .NET Framework update, so check both against your deployments.

- **[How Meta uses Oblivious HTTP](https://engineering.fb.com/2026/12/10/security/oblivious-http-ohttp-raising-the-bar-for-privacy-at-meta/)** (Dec. 10): The relay sees the IP address but not request contents; the service sees contents but not that IP. The piece explains uses and limitations, including timing and size metadata.
- **[Open run records for EU AI Office evaluations](https://huggingface.co/blog/evaleval-eu-ai-office)** (Dec. 10): Standardized cards and run logs make task selection and judging easier to audit. These are benchmark records, not estimates of manipulation in deployed products.
