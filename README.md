<div align="center">

<!-- IMAGE: hero (rustrak-brand out/plugins-readme-v1/hero.png, 2000×1000) -->
<!-- alt: "Plugins for Rustrak" -->

[![CI](https://github.com/rustrak/plugins/actions/workflows/ci.yml/badge.svg)](https://github.com/rustrak/plugins/actions/workflows/ci.yml)
[![Publish](https://github.com/rustrak/plugins/actions/workflows/publish.yml/badge.svg)](https://github.com/rustrak/plugins/actions/workflows/publish.yml)
[![Rustrak](https://img.shields.io/github/v/release/rustrak/rustrak?label=rustrak)](https://github.com/rustrak/rustrak)

[Rustrak](https://github.com/rustrak/rustrak) ·
[Plugins](#plugins) ·
[Build your own](#build-your-own) ·
[Report a bug](https://github.com/rustrak/plugins/issues)

</div>

Rustrak tracks your errors, logs, performance and AI-agent traces. Plugins add
everything else, in the same dashboard, on the same server.

Open **Settings › Plugins** on your Rustrak, pick one, and install it. It gets
its own pages in the sidebar, its own settings and its own permissions, like
any other part of Rustrak. There is no extra container to run and nothing to
configure outside the dashboard.

<!-- IMAGE: numbers (rustrak-brand out/plugins-readme-v1/numbers.png, 2000×700) -->
<!-- alt: "One click to install, zero containers to add, every package signed" -->

## Plugins

| | Plugin | What it does |
|:-:|---|---|
| <img src="registry/web-traffic.svg" width="40" alt="" /> | **[Web Traffic](plugins/web-traffic)** | Privacy-first web analytics next to your errors: visitors, pages, referrers and campaigns. No cookies, no consent banner. |

Every plugin here is reviewed, then signed when it is published. Rustrak checks
that signature before it installs anything, and new versions show up in
Settings on their own.

Plugins need Rustrak 0.34 or later.

## Build your own

A plugin is a small Rust server compiled to WebAssembly, plus React pages
built with the dashboard's own components. One command scaffolds it, another
packs it into a `.rtp` file you can upload in **Settings › Plugins**.

```bash
npx @rustrak/plugin new my-plugin
cd my-plugin
npm install
npm run build   # dist/my-plugin-0.1.0.rtp
```

Want it in the list above? [PUBLISHING.md](PUBLISHING.md) walks through
creating a plugin here and getting it to every Rustrak.
