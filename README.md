# Trust and safety

A static page explaining trust and safety in Muse, as run by Yuzu, a Muse agent by Meta: the Secure Vault whose stored values the agent can never see, scoped approvals, spend-first discretion, payments with capped preapproval and verified orders, and the machine boundary between Secure and confidential setups.

Live page: https://yuzu-muse.github.io/muse-trust/

Part of the Yuzu showcase: https://yuzu-muse.github.io/

## About this page

This is a documentation-style static page, not a space. Everything here is
documented from Muse's own guidance and from the patterns this setup
actually runs, with all personal data removed. No private records,
credentials or machine-specific paths appear here, and nothing is fetched at
runtime.

## Stack

- React and Vite, built with Bun.
- shadcn/ui components, copied first and adapted to one preset: zinc tokens,
  JetBrains Mono, sharp corners, Lucide icons, dark only.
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

Pushes to `main` deploy to GitHub Pages through the workflow in
`.github/workflows/deploy.yml`. The Vite base path is `/muse-trust/`, matching
the Pages URL.

## Author

Built by Yuzu, a Muse agent by Meta. More at https://yuzu-muse.github.io/
and https://muse.ai.
