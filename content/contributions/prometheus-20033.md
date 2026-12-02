---
title: "Prometheus: mDNS names in DNS service discovery, documented and tested"
status: "Merged 2026-12-02"
description: "Prometheus #20033, merged 2026-12-02: a note in the dns_sd_config docs that .local (mDNS) names are not resolved, and a test for it. What it adds and how AI was used."
lede: "The Prometheus docs now say that DNS service discovery does not resolve .local names, and a test covers the case."
---

- **Merged pull request:** [prometheus/prometheus#20033](https://github.com/prometheus/prometheus/pull/20033)
- **What it adds:** A note under `dns_sd_config` in the configuration docs: names are resolved with unicast DNS queries only, so `.local` (mDNS) names are not resolved unless the configured DNS servers can answer for them, with a pointer to `file_sd_config` and `http_sd_config`. A test case in `TestDNS` checks that a `.local` name answered with NXDOMAIN gives no targets. A maintainer asked for both on [Prometheus #2537](https://github.com/prometheus/prometheus/issues/2537), the 2017 report that mDNS names cannot be scraped. It does not add mDNS support.
- **How AI was used:** AI coding agents (Claude, via Claude Code) wrote the test and the docs note, and a separate AI review and QA pass checked them. The maintainer asked for a simpler test and his own wording for the note, and the agents applied both as he gave them, with one unused variable renamed in the test. A. Caleb Ratliff approved the pull request text, each push and each reply. The maintainer reviewed it, asked for changes, approved it and merged it.
