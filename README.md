# asceNDYA

One repository for every asceNDYA application, with shared code kept in one place.

## Layout

    apps/            One folder per application
      webpage/       The public website (plain HTML, no build step)
      erp/           The ERP system (not started yet)
    packages/        Code shared between apps
      ui/            Brand colours, fonts and common UI pieces
      config/        Shared lint, format and TypeScript settings
      utils/         Shared helper functions
    docs/            Notes and decisions that cover more than one app
    scripts/         Repo-wide helper scripts
    package.json     Workspace root
    pnpm-workspace.yaml   Tells pnpm which folders are workspace packages
    turbo.json       Turborepo task settings (build, dev, lint, test)

## Tooling

The repo uses **pnpm workspaces** to link apps and packages together, and
**Turborepo** to run tasks across them with caching.

The website itself needs none of this: open `apps/webpage/index.html` in a
browser. The tooling only matters once an app or package has a `package.json`.

To set it up the first time (needs Node.js 20 or newer):

    corepack enable
    corepack use pnpm@latest     # records the pnpm version in package.json
    pnpm install

Then, from the repo root:

    pnpm dev       Run every app's dev server
    pnpm build     Build every app and package
    pnpm lint      Lint everything
    pnpm test      Test everything

## Adding an app or package

1. Make a folder under `apps/` (an application) or `packages/` (shared code).
2. Add a `package.json` with a name like `@ascendya/erp`.
3. To use a shared package from an app, add it as a dependency:
   `"@ascendya/ui": "workspace:*"`, then run `pnpm install`.
