# Grooming studio website

[![CI](https://github.com/hu553in/grooming-studio/actions/workflows/ci.yml/badge.svg)](https://github.com/hu553in/grooming-studio/actions/workflows/ci.yml)
[![Vercel Deploy](https://deploy-badge.vercel.app/vercel/grooming-studio-hu553in)](https://grooming-studio-hu553in.vercel.app/)

Website for [a pet grooming studio](https://grooming-studio-hu553in.vercel.app) in Omsk, Russia.

## Setup

Requires Bun, plus `actionlint` and `cog` for local checks.

```bash
bun ci
bun dev
```

Open <http://localhost:5173>.

## Development

```bash
bun check:all
```

Use `bun check:fix` to apply supported fixes before the full check, or `bun check:static` for
offline static checks. `bun run build` writes the production build to `dist/`.

## License

[MIT](LICENSE)
