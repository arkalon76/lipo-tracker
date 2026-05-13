# lipo

> Track the life of your FPV LiPo packs from first charge to retirement.

A terminal-first tool for FPV pilots who own too many LiPos to keep in their head. Each pack gets an ID, a sticker, and a history. `lipo` watches the trends — internal resistance, cell balance, capacity, storage voltage — and tells you when a pack is healthy, when to watch it, and when to retire it.

**Status:** Early development. Not yet usable. See [TASKS.md](./TASKS.md) for the roadmap.

---

## Why this exists

FPV pilots typically own 20–80+ packs. A pack lasts maybe 150–300 cycles, but degrades silently. Cell drift, IR creep, capacity loss — all gradual until the day a pack puffs mid-flight or sags on the throttle punch and you hit a tree.

Most pilots track this in their head or a spreadsheet. `lipo` aims to do better by treating each pack as a tracked entity with a real lifecycle, and surfacing the small warning signs early.

## Core concepts

- **Pack** — a physical battery (`A07`, `B12`, etc). Stickered with a QR code. Has a chemistry, a capacity, a birthday.
- **Cycle** — one charge or discharge event. Records voltage, mAh, IR, cell balance.
- **Session** — a flying session. Groups the cycles from one outing so you can review what each pack did.

## Sneak peek

```
$ lipo log A07
Pack A07 (6S 1300 GNB, cycle 47)
  Post-flight voltage per cell? 3.71 3.72 3.70 3.71 3.69 3.72
  Flight time? 2:45
  Notes? felt punchy, no sag

  ✓ Logged. Storage charge due in 3 days if not flown.
  ⚠ Cell 5 is 0.03V below pack avg — watch this.
```

```
$ lipo fleet
ID    Chem      Cycles  Health   Last flown    Status
A01   6S 1300      142   ████░░   3 days ago    HEALTHY
A07   6S 1300       47   █████░   today         HEALTHY
A12   6S 1300      203   ██░░░░   1 week ago    ⚠ RETIRE SOON
B03   4S 850        89   ███░░░   2 weeks ago   ⚠ CELL 2 LAGGING
B04   4S 850       312   █░░░░░   2 months ago  ✗ RETIRED
```

## Stack

- **Runtime:** Node 20+ (single binary distribution via `tsup` / `pkg`)
- **TUI:** [Ink](https://github.com/vadimdemedes/ink) for interactive views
- **CLI parsing:** [commander](https://github.com/tj/commander.js)
- **Storage:** SQLite via `better-sqlite3` — single file at `~/.lipo/fleet.db`
- **Validation:** Zod for all external input boundaries
- **Tests:** Vitest
- **Build:** tsup
- **Distribution:** npm + Homebrew tap

Strict TypeScript throughout. No `any`. `unknown` at boundaries, branded types for IDs.

## Roadmap

The full task breakdown lives in [TASKS.md](./TASKS.md). High-level phases:

1. Foundation — repo, tooling, hello-world CLI
2. Data model — types, schemas, storage
3. Pack management — add, list, show, archive
4. Cycle logging — the daily-driver command
5. Fleet TUI — the killer view
6. Sessions — group cycles by outing
7. Charger import — ISDT/HOTA CSV
8. QR labels — printable stickers
9. Ship v1.0 — docs, release, distribution

## License

MIT (planned).

## Author

Built by [Kenth Fagerlund](https://github.com/kenthfagerlund) — founder of [DUBFPV](https://dubfpv.ie), Dublin's FPV racing club.
