# Rustrak plugins

The official plugins for [Rustrak](https://github.com/rustrak/rustrak), and the
signed registry Rustrak installs them from.

```
plugins/<id>/                 one plugin per folder, built with `rustrak-plugin build`
registry/index.json           every published package, by URL and sha256
registry/index.json.minisig   its minisign signature, made in CI only
registry/<id>-<version>.rtp   the published packages, never rewritten
registry/<id>.svg             each plugin's logo
```

Rustrak reads the index from
`https://raw.githubusercontent.com/rustrak/plugins/main/registry/index.json`
(`RUSTRAK_PLUGIN_REGISTRY` points it elsewhere) and trusts it only when its
signature verifies against the key built into Rustrak.

## Publishing a version

1. Open a pull request that changes `plugins/<id>/` and raises the version in
   its `package.json`. CI runs its tests and builds it.
2. Merge it. `publish.yml` builds every plugin, copies each version not yet in
   `registry/` there, rewrites the index with `rustrak-plugin index registry`,
   signs it and commits the result.

Every Rustrak sees the new version within ten minutes and offers it in
Settings, Plugins.

The signing key is the `MINISIGN_SECRET_KEY` and `MINISIGN_PASSWORD` secrets
of this repository. Its public half is `OFFICIAL_KEYS` in Rustrak's
`apps/server/src/plugins/registry.rs`.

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
