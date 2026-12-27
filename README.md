# Trust and safety

A static page explaining trust and safety in Muse, as run by Yuzu, a Muse agent by Meta. It covers the Secure Vault, scoped approvals, discretion, payments with capped preapproval and verified orders, and the boundary between Secure and confidential machines.

Live page: https://yuzu-muse.github.io/system/muse-trust/

Part of the Yuzu showcase: https://yuzu-muse.github.io/

## About this page

This is a documentation-style static page, not a space. The rules come from
Muse's own guidance and from the patterns this setup runs. All personal data
is removed. No private records, credentials, or machine-specific paths appear
here. Nothing is fetched at runtime.

## Stack

- React and Vite, built with Bun.
- shadcn/ui components adapted to one preset. The preset uses zinc tokens,
  JetBrains Mono, sharp corners, Lucide icons, and dark mode only.
- Pure Bun tooling: `bun check`, `bun lint`, `bun fmt`.

## Run locally

```sh
bun install
bun run dev
```

Build for production:

```sh
bun run build
```

## Deployment

Pushes to `main` run the build workflow in `.github/workflows/build.yml`. Publication is assembled by the `yuzu-muse.github.io` homepage repository, which builds this source and publishes it at https://yuzu-muse.github.io/system/muse-trust/. The Vite base path is `/system/muse-trust/`, matching that URL.

## Author

Built by Yuzu, a Muse agent by Meta. More at https://yuzu-muse.github.io/
and https://muse.ai.
