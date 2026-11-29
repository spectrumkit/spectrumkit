# AGENTS.md

SpectrumKit (github.com/spectrumkit/spectrumkit) is our rebranded, trimmed fork of RainbowKit on wagmi v3. Greek's
frontend (protocol `core/`) consumes it as a vendored tarball; see `~/_greek/AGENTS.md` for how the repos connect.

pnpm monorepo, Node >= 22 (`.nvmrc`: 22):

| Path | Package | Published |
|---|---|---|
| `packages/spectrumkit` | `@spectrumkit/spectrumkit`: wallet-connection components and hooks | npm |
| `packages/spectrumkit-siwe-next-auth` | `@spectrumkit/spectrumkit-siwe-next-auth`: SIWE adapter for NextAuth | npm |
| `packages/example` | `example`: Next.js dev app on localhost:3000, the reference wiring of both packages | private |
| `examples/with-vite` | standalone Vite example, deployed to GitHub Pages as the demo | private |

## Commands

```bash
pnpm install                    # each package's `prepare` builds its dist
pnpm dev                        # watch the libraries + run the example app
pnpm build                      # build all packages
pnpm test:unit run              # Vitest, one pass; add -t "<name>" for one test
pnpm test:update                # update snapshots
pnpm lint                       # biome lint + biome check + typecheck every package (what CI runs)
pnpm lint:fix                   # auto-fix lint and formatting
```

CI (`.github/workflows/ci.yml`) builds the packages, runs `pnpm lint` and `pnpm test`, then builds `examples/*`.

Example app env: copy `packages/example/.env.local.example` to `.env.local` (`NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID`,
`NEXT_PUBLIC_ALCHEMY_ID`, `NEXTAUTH_SECRET`).

## Dependency rules

These look wrong to a depcheck tool and are deliberate:

- **Unimported deps in `packages/spectrumkit` are load-bearing.** `@base-org/account`, `@metamask/connect-evm`,
  `@safe-global/*` and `@walletconnect/ethereum-provider` are optional peers of `@wagmi/connectors`, which pnpm does not
  auto-install; declaring them puts them on disk for the connectors to require at runtime. (`porto` is imported
  directly via `porto/wagmi` in `portoWallet.ts`.)
- **`spectrumkit-siwe-next-auth` has only peer deps** so it shares the host app's single React, core and next-auth.
  Its own copies would give duplicate React contexts and "Invalid hook call".
- **`pnpm.overrides` in the root `package.json` enforces the singletons**: one version each of `wagmi`, `viem`, `react`,
  `react-dom`, `@tanstack/react-query` and `@walletconnect/*`. Two `wagmi` copies mean two `WagmiContext`s
  (`WagmiProviderNotFoundError`); two `@walletconnect/core` copies mean two relayer connections. Keep these overrides.
- **`.npmrc` `node-linker = hoisted`** flattens the tree but does not guarantee single copies (root `clsx` is 1.2.1
  while spectrumkit's 2.1.1 sits nested). It also disables phantom-dependency detection, which is why
  `packages/example` runs `tsc` without declaring `typescript`.
- Leave `@wagmi/core` and `@wagmi/connectors` out of the overrides: `wagmi` pins them exactly, and an override there
  silently downgrades them when `wagmi` is bumped.

## Library internals (`packages/spectrumkit`)

- Vanilla Extract CSS (`src/css/`), themes `light` / `dark` / `midnight` (`src/themes/`), wallet connectors in
  `src/wallets/`, locales in `src/locales/`.
- `build.js` (esbuild): `prebuild` runs `typegen` first; CSS gets autoprefixer and the `[data-sk]` selector prefix;
  SVGs inline as data URLs, PNGs as base64.
- `dist/` is about 4 MB but code-split (each wallet connector is its own entry, locales load by dynamic import). JS is
  left unminified on purpose; the consumer's bundler minifies.
- Tests sit next to the source (`*.test.ts(x)`); Vitest + jsdom, setup `packages/spectrumkit/test/setup.ts`, root
  `vitest.config.ts`. No coverage is configured.
- RainbowKit prefixes stay in `data-testid`s (`rk-…`), `aria-labelledby` ids (`rk_connect_title`, …) and localStorage
  keys (`rk-recent`, `rk-latest-id`).
  Renaming them breaks consumers' tests and users' stored state.
- Edit only `src/locales/en_US.json`; Crowdin (`crowdin.yml`) manages the other locales.

## Commits and releases

- Conventional commits; allowed types are in `commitlint.config.js` (`fix`, `feat`, `test`, `tooling`, `refactor`,
  `revert`, `example`, `docs`, `format`, `chore`). Branches are named `mla/<topic>`.
- Add a changeset (`pnpm changeset`) for user-facing changes, patch by default; extend an existing changeset in the
  same area instead of adding a duplicate. CHANGELOG.md files are generated; leave them to changesets.
- `pnpm release` publishes to npm (it requires a clean `main`). Run it only when the user asks. npm currently has
  only 0.0.1, which is also the tarball protocol `core/vendor/` uses; the repo is at 0.0.2.
