# Publishing

How to create a plugin in this repository, and how a version of it gets to
every Rustrak.

## Create a plugin

From the repository root, scaffold it under `plugins/`:

```bash
cd plugins
npx @rustrak/plugin new my-plugin
cd ..
pnpm install
```

`plugins/*` is a pnpm workspace, so the new plugin installs with the rest. The
scaffold builds as it is: a working example that records page views, with a
route, a page and an issue widget to replace with your own.

```
plugins/my-plugin/
  rustrak.config.ts       name, minimum Rustrak version, permissions, settings
  package.json            id (the package name) and version
  Cargo.toml              the server side: everything under src/server/
  src/server/routes/      HTTP routes, #[get], #[post] and friends
  src/server/models/      the plugin's own SQLite database, through ctx.db()
  src/ui/routes/          dashboard pages, built with @rustrak/plugin/ui
  src/ui/widgets/         pieces it adds to Rustrak's own pages
  src/messages/           its strings, en.json and es.json
  readme/                 its page in the Settings › Plugins catalog, en.md and es.md
  logo.svg                its mark wherever Rustrak shows it: replace it
```

Tables go in `migrations/` as numbered SQL files (`0001_init.sql`, …),
forward-only. A table with a `created_at` column follows the retention set in
Rustrak's Storage page. See `plugins/web-traffic` for a complete plugin.

## Build and test it

```bash
cd plugins/my-plugin
pnpm build    # dist/my-plugin-<version>.rtp
```

Add a `test` script to its `package.json`, as `web-traffic` has
(`rustrak-plugin generate && cargo test && vitest run`): CI runs `pnpm test`
and `pnpm build` on every plugin.

To try it, upload the `.rtp` on a Rustrak 0.34 or later in
**Settings › Plugins**, or send it to `POST /api/settings/plugins`.

## Add it to the README

Add a row to the table in [README.md](README.md), with `registry/<id>.svg` as
its logo. The file appears in `registry/` with its first published version.

## Publish a version

1. Open a pull request that changes `plugins/<id>/` and raises the version in
   its `package.json`. CI runs its tests and builds it.
2. Merge it. `publish.yml` builds every plugin, copies each version not yet in
   `registry/` there, rewrites the index with `rustrak-plugin index registry`,
   signs it and commits the result.

Every Rustrak sees the new version within ten minutes and offers it in
Settings › Plugins. A published version is never rewritten: to fix one,
publish the next.

## The registry

```
registry/index.json           every published package, by URL and sha256
registry/index.json.minisig   its minisign signature, made in CI only
registry/<id>-<version>.rtp   the published packages, never rewritten
registry/<id>.svg             each plugin's logo
```

Rustrak reads the index from
`https://raw.githubusercontent.com/rustrak/plugins/main/registry/index.json`
(`RUSTRAK_PLUGIN_REGISTRY` points it elsewhere) and trusts it only when its
signature verifies against the key built into Rustrak
(`RUSTRAK_PLUGIN_REGISTRY_KEYS` trusts more keys).

The signing key is the `MINISIGN_SECRET_KEY` and `MINISIGN_PASSWORD` secrets
of this repository. Its public half is `OFFICIAL_KEYS` in Rustrak's
`apps/server/src/plugins/registry.rs`.
