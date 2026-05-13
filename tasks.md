# TASKS

**How to use this file:** One phase at a time. One task at a time. Don't read ahead — it'll make you anxious. The phases below are sequential; finish the current one before peeking at the next.

Each task is sized to fit in **one sitting** (30–90 min). If a task feels bigger than that, it's broken — open an issue and split it.

Tasks marked `[TS]` are deliberate TypeScript learning moments. Slow down on those.

Tasks marked `[stretch]` are nice-to-haves. Skip them on first pass.

---

## 🎯 Current focus

> Phase 1 — Foundation. Goal: a `lipo --help` that prints and a CI that's green.

---

## Phase 1 — Foundation

*Boring but necessary. Don't optimise — just get a heartbeat.*

- [ ] Create the GitHub repo `lipo`, public, MIT license, with a default `main` branch
- [ ] `npm init -y` and pin Node version with `.nvmrc` (Node 20 LTS)
- [ ] Install TypeScript, set up `tsconfig.json` with `"strict": true`, `"noUncheckedIndexedAccess": true`, `"exactOptionalPropertyTypes": true`
- [ ] Install and configure ESLint + Prettier (use `@typescript-eslint` strict preset)
- [ ] Install Vitest, write one trivial test (`expect(1 + 1).toBe(2)`), make sure `npm test` works
- [ ] Install `commander` and `tsup`
- [ ] Create `src/cli.ts` with a working `lipo --help` and `lipo --version`
- [ ] Add `tsup` build config, verify `npm run build` produces a working binary at `dist/cli.js`
- [ ] Add a `bin` field to `package.json` so `npm link` makes `lipo` callable globally
- [ ] Set up GitHub Actions: `lint`, `typecheck`, `test`, `build` — all green on push
- [ ] Write a one-paragraph commit-message convention in `CONTRIBUTING.md` (Conventional Commits is fine)

**Done when:** you can type `lipo --help` in your terminal and CI is green on `main`.

---

## Phase 2 — Data Model

*This is where the real TypeScript learning happens. Take your time. This is the foundation everything else stands on.*

- [ ] Sketch the data model in a `docs/model.md` file. Pack, Cycle, Session — fields, relationships, lifecycle
- [ ] `[TS]` Create `src/domain/ids.ts` with **branded types** for `PackId`, `CycleId`, `SessionId`. Add small constructor functions (`packId(s: string): PackId`)
- [ ] `[TS]` Define `Chemistry` as a discriminated union (`{ kind: 'lipo', cells: number, mAh: number }` etc.) — leaves room for LiHV, Li-ion later
- [ ] `[TS]` Write Zod schemas for `Pack`, `Cycle`, `Session` in `src/domain/schemas.ts`. Use `z.infer` to derive the TS types from the schemas
- [ ] Install `better-sqlite3`, create `src/storage/db.ts` that opens `~/.lipo/fleet.db` (use `os.homedir()`, create dir if missing)
- [ ] Write the initial schema migration: `packs`, `cycles`, `sessions` tables. Keep it in `src/storage/migrations/001-init.sql`
- [ ] Build a tiny migration runner: read migrations folder, track applied ones in a `_migrations` table, run pending
- [ ] `[TS]` Implement a `PackRepository` class with `findById`, `list`, `insert`, `update`, `archive`. Type the return values precisely — `Pack | null` for `findById`, never throw for missing
- [ ] Same for `CycleRepository` and `SessionRepository`
- [ ] Write unit tests for each repository using an in-memory SQLite (`:memory:`)

**Done when:** you can insert and read a Pack through the repository in a test, with no `any` anywhere in `src/domain` or `src/storage`.

---

## Phase 3 — Pack Management

*First user-facing feature. Resist the urge to make it pretty yet — the TUI comes later.*

- [ ] `lipo pack add` — interactive prompt for chemistry, capacity, label. Use `@inquirer/prompts`. Saves to DB
- [ ] `lipo pack add --id A07 --chem 6S1300 --brand GNB` — non-interactive form for scripting
- [ ] `lipo pack list` — simple table output (use `cli-table3` for now, Ink later)
- [ ] `lipo pack show <id>` — full detail view of one pack
- [ ] `lipo pack archive <id>` — soft-delete (sets `retired_at`, never hard-deletes)
- [ ] `lipo pack rename <old-id> <new-id>` — rare but useful
- [ ] Add a `--json` flag to all read commands for scripting
- [ ] Integration test: add a pack, list it, show it, archive it — all via the CLI surface

**Done when:** you can manage a fleet of 5 fake packs through pure CLI commands.

---

## Phase 4 — Cycle Logging

*The daily driver. This is the command you'll actually use after every flight.*

- [ ] `lipo log <pack-id>` — interactive. Prompts for per-cell voltages, flight time, notes
- [ ] `[TS]` Parse cell voltages from a space-separated string into a typed `CellVoltages` tuple. The cell count must match the pack's chemistry — use a runtime check + a `Result<CellVoltages, ParseError>` return
- [ ] Calculate pack-average voltage and cell drift on the fly, show warnings inline (`⚠ Cell 5 is 0.03V below avg`)
- [ ] Set `last_storage_warning_at` if any cell is above 3.85V — used later by the storage check
- [ ] `lipo log <pack-id> --voltages 3.71,3.72,...` — non-interactive form
- [ ] `lipo history <pack-id>` — last N cycles for a pack, as a table
- [ ] `lipo undo` — remove the most recent cycle (mistakes happen)

**Done when:** you can log a real cycle from your bench in under 30 seconds.

---

## Phase 5 — Fleet TUI

*The showpiece. This is what people screenshot.*

- [ ] Install Ink, get a `lipo fleet` command rendering a static "hello fleet" component
- [ ] `[TS]` Define a `FleetRow` type with computed fields (health, status, last-flown). Write a pure function `computeFleetRow(pack, cycles): FleetRow`
- [ ] Render the fleet as a table in Ink — ID, chem, cycles, health bar, last flown, status
- [ ] Add status calculation: `HEALTHY` | `WATCH` | `RETIRE_SOON` | `RETIRED`. Use a discriminated union with reasons attached (`{ kind: 'WATCH', because: 'cell_drift' }`)
- [ ] Add a health-bar component that renders `████░░` based on a 0–1 score
- [ ] Add keyboard nav: `j`/`k` to move selection, `enter` to drill into a pack
- [ ] Pack detail view: voltage chart over time (use ASCII spark lines, e.g. `asciichart`)
- [ ] `[stretch]` Filter/sort hotkeys: `s` sort, `/` filter by chemistry
- [ ] `[stretch]` Live-refresh mode (`--watch`) that re-renders on DB changes

**Done when:** `lipo fleet` looks good enough that you'd happily post a screenshot to r/fpv.

---

## Phase 6 — Sessions

*Group cycles by flying outing. Small phase, mostly bookkeeping.*

- [ ] `lipo session start "<name>"` — opens a session, prints session ID
- [ ] `lipo session end` — closes the open session (only one open at a time)
- [ ] Modify `lipo log` to auto-attach cycles to the open session if there is one
- [ ] `lipo session show <id>` — recap: packs flown, total flight time, total mAh consumed, any warnings raised
- [ ] `lipo session list` — recent sessions

**Done when:** you can run a "fake session" — open, log 3 cycles, close — and see a coherent recap.

---

## Phase 7 — Charger Import

*Killer feature. The mAh-in figure from your charger is the real capacity measurement.*

- [ ] Document the ISDT app's CSV export format in `docs/imports/isdt.md` (column names, units, quirks)
- [ ] `[TS]` Define an `ImportSource` discriminated union: `{ kind: 'isdt', ... } | { kind: 'hota', ... } | { kind: 'manual', ... }`. Each parser returns the same normalised `ImportedCycle[]` type
- [ ] Write the ISDT CSV parser with Zod validation row-by-row. Surface row-level errors with line numbers
- [ ] `[TS]` Implement a `Result<T, E>` type and use it for the parser return. No throwing
- [ ] `lipo import isdt <file.csv>` — parses, shows a dry-run preview, asks for confirmation, then writes
- [ ] Reconciliation logic: if a manually-logged cycle and an imported cycle look like the same event (same pack, within 2 hours), merge them rather than duplicating
- [ ] `[stretch]` HOTA charger format
- [ ] `[stretch]` ToolkitRC format

**Done when:** you can import a real charger log and the cycles show up correctly in `lipo history`.

---

## Phase 8 — QR Labels

*Small but delightful. Optional for v1.0 — ship without if running short on time.*

- [ ] `lipo label <pack-id>` — generates a PNG with the pack ID, chemistry, and a QR code
- [ ] QR encodes a URL like `lipo://pack/A07` (custom scheme — no server needed for v1)
- [ ] Configurable label size via `--size 29x90` (Brother QL standard)
- [ ] `lipo label --all` to regenerate the whole fleet's labels
- [ ] Document recommended printers and label stock in `docs/labels.md`

**Done when:** you've printed and stuck a label on one real pack.

---

## Phase 9 — Ship v1.0

*The boring final stretch. Worth doing properly — it's what people see first.*

- [ ] Polish README: real screenshots, animated GIF of `lipo fleet`, install instructions
- [ ] Write a `CHANGELOG.md`
- [ ] Set up `semantic-release` or just tag manually
- [ ] Publish to npm under your account
- [ ] Create a homebrew tap (`kenthfagerlund/homebrew-tap`) and ship a formula
- [ ] Post on r/Multicopter, r/fpv, the DUBFPV Discord, Hacker News (Show HN)
- [ ] Add issue templates and a `CONTRIBUTING.md`
- [ ] Tag `v1.0.0`

**Done when:** a stranger can run `brew install kenthfagerlund/tap/lipo` and log their first cycle.

---

## 🅿️ Parked / Future

Things that came up but aren't for v1.0. Don't touch these until 1.0 ships.

- Bluetooth integration with battery checkers (HOTA H6 Pro, ToolkitRC M6)
- Multi-user sync (cloud or LAN)
- Web companion / PWA for QR scanning
- Pack lending: track who you've lent a pack to
- Cost-per-flight reporting
- Charger profile recommendations based on pack health
- Integration with a flight log (Speedybee Bluetooth, BetaFlight blackbox)
- Predictive retirement using a simple regression on IR slope

---

## TypeScript learning index

Tasks that exercise specific TS muscles, for when you want to revisit a concept:

- **Branded types:** Phase 2 (`PackId`, `CycleId`)
- **Discriminated unions:** Phase 2 (`Chemistry`), Phase 5 (`Status`), Phase 7 (`ImportSource`)
- **Zod + `z.infer`:** Phase 2 (schemas)
- **`Result<T, E>`:** Phase 4 (cell voltage parsing), Phase 7 (imports)
- **`unknown` at boundaries:** Phase 7 (CSV row parsing)
- **Tuple types & fixed-length arrays:** Phase 4 (`CellVoltages`)
- **Generics on a class:** Phase 2 (repository pattern, if you want to abstract)
