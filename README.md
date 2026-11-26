# Rustrak plugins

The official plugins for [Rustrak](https://github.com/rustrak/rustrak), and the
signed registry Rustrak installs them from.

```
plugins/<id>/      one plugin per folder, built with `rustrak-plugin build`
index.json         the registry: every published package, by URL and sha256
index.json.minisig its minisign signature, made in CI only
```

Rustrak reads the index from
`https://raw.githubusercontent.com/rustrak/plugins/main/index.json`
(`RUSTRAK_PLUGIN_REGISTRY` points it elsewhere).

## Develop a plugin

```bash
pnpm install
cd plugins/web-traffic
pnpm build    # dist/<id>-<version>.rtp
pnpm test     # cargo test and vitest
```

Install the `.rtp` on a Rustrak from Settings, Plugins, or with
`POST /api/settings/plugins`.

## Plugins

| Plugin | What |
|---|---|
| [`web-traffic`](plugins/web-traffic) | Privacy-first web traffic: visitors, pages, referrers and campaigns, without cookies |
