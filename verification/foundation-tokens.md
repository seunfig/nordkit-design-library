# Nordkit foundation tokens · [NOR-46](https://linear.app/nordkit/issue/NOR-46)

Nordkit DL `start` · Default theme · 2027-01-02. This is a grouped inventory, not a generated token export. Count each Nordkit declaration once, not once per mode. All 339 had nonempty Light and Dark values. Light is the fallback and light preference; Dark follows dark preference.

| Group paths under `nk` | Count | Check |
|---|---:|---|
| palette | 244 | Color; 22 scales × 11 shades plus base white and black. Identical across modes. |
| color | 35 | Action, border, focus, muted, sketch, status and surface roles |
| type | 15 | Family, size, weight, leading and tracking; font files are separate |
| space, size, border, radius, layout, effect | 31 | Length declarations, including layout and blur |
| shadow, focus, motion, opacity | 14 | Elevation, outline dimensions, timing and opacity; focus colors counted under color |
| **Total** | **339** | **Both modes populated** |

## Baseline versus current scope

[06A](https://linear.app/nordkit/issue/NOR-39) accepted the [244 primitives](../docs/references/tailwindcss.md), excluding proposed alpha scales. [06B](https://linear.app/nordkit/issue/NOR-44) recorded 25 neutral preset roles, not the entire current color group. Earlier batches recorded [14 typography tokens](https://linear.app/nordkit/issue/NOR-45), [28 lengths](https://linear.app/nordkit/issue/NOR-43) and [12 interaction tokens](https://linear.app/nordkit/issue/NOR-42). Those are historical work scopes, not an additive current manifest. Inter Tight remains available separately from the Inter and DM Mono specimens.

## Mapping and alias examples

Use slash-separated reference paths. Preserve the `nk` prefix, group order, numeric shade and hyphens inside a segment. For example, Nordcraft `--nk--color--action--primary-foreground` maps to `nk/color/action/primary-foreground`. Keep modes as values, not name suffixes. Preserve alias targets rather than flattening everything to Light literals.

| Reference path | Light | Dark |
|---|---|---|
| `nk/color/surface/foreground` | `nk/palette/neutral/800` | `nk/palette/neutral/100` |
| `nk/color/focus/outline` | `nk/color/surface/foreground` | `nk/color/surface/foreground` |
| `nk/color/action/primary` | `nk/palette/neutral/800` | `nk/palette/neutral/100` |
| `nk/color/action/primary-foreground` | `nk/palette/neutral/50` | `nk/palette/neutral/800` |

[Common source: coss UI](../docs/references/coss-ui.md), preset revision `aede69db2617f2db280be19bc2628630eafe0517`. Dark background mixes neutral 950 with 5% white; popover mixes that background with 2% white rather than the website's 4% / 4%. Supporting copy keeps muted foreground in Light and mixes 80% muted foreground with 20% surface foreground in Dark. The stronger foreground outline supplements the original ring.

These are sampled aliases, not a full dependency graph audit. Before claiming Cape parity, compare the complete path sets, types, units, mode values and alias targets, and record unsupported mixes or naming collisions. No synchronization is asserted. See [runtime checks](foundation-checks.md).
