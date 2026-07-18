# Landing Page — Project Config

This folder contains the configuration files for the landing-page project,
split out from the original single `Landing Page` file (which had seven config
files concatenated together into one).

## Files

| File | Purpose |
|------|---------|
| `components.json` | shadcn/ui component configuration |
| `next.config.mjs` | Next.js build configuration |
| `package.json` | Dependencies and npm scripts |
| `postcss.config.mjs` | PostCSS / Tailwind pipeline |
| `tailwind.config.ts` | Tailwind theme and design tokens |
| `tsconfig.json` | TypeScript compiler configuration |

## Note on the lockfile

The original bundle contained only a 5-line truncated `pnpm-lock.yaml` header,
not a complete lockfile. It was intentionally omitted — a partial lockfile is
invalid. Run `pnpm install` to generate a fresh, complete `pnpm-lock.yaml`.

## Getting started

```bash
pnpm install
pnpm dev
```
