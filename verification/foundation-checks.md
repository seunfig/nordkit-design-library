# Foundations · [NOR-46](https://linear.app/nordkit/issue/NOR-46)

Review record · 2027-01-02 · [Parent NOR-35](https://linear.app/nordkit/issue/NOR-35). Sampled results, not release approval or a WCAG audit.

## Scope and structure

The [original Nordcraft Kit run](https://start-nordcraftkit.nordcraft.site/playground) on `start` used editor captures of live DOM readings on 2027-01-01. Follow-up: [Nordkit DL `start` → Playground → Foundations](https://start-nordkitdl.nordcraft.site/playground), owner screenshots and linked manual acceptance records. Browser and OS versions were not recorded. No input was synthesized in the editor.

Nordkit DL `start` matched `main` at review, not proof of the original edit branch. Validation found no issues in `watchFoundations`, `nk-foundation-checks`, `nk-foundation-preview` or `nk-playground`. See the [token inventory, aliases and source differences](foundation-tokens.md).

## Geometry and visual checks

[06D evidence](https://linear.app/nordkit/issue/NOR-43). Outer CSS heights in both pinned modes, including borders. Title uses one border box. Disclosure is native, not the reusable Button. Target measures its centered transparent child, not all controls. Panel readings used a non-coarse pointer. A dash means unrecorded, not zero.

| CSS viewport | Density and state | Expected | Title / disclosure / UI input | Target | Sample overflow | Source |
|---:|---|---:|---|---:|---|---|
| 639 | Default, resting | 36 | 36 / 36 / 36 | 44 | No | Original panel |
| 640 | Default, resting | 32 | ~32 / 32 / — | — | — | 06D snapshots only |
| 639 | Compact, resting, reduced motion | 32 | 32 / 32 / 32 | 44 | No | Jan 2, 00:02:08 |
| 639 | Compact, simulated focused invalid | 32 | 32 / 32 / 32 | 44 | No | Jan 1, 23:56:01 |
| 640 | Compact, simulated focused invalid | 28 | 28 / 28 / 28 | 44 | No | Original panel |
| 900 | Default, resting, Chrome 200% | 32 | 32 / 32 / 32 | 44 | No | Jan 2, 00:20:30 and unobstructed view |

The stacked 639px samples and side-by-side 1820px Compact samples show wrapping and separation between modes. At 1820px the playground shell changes while the specimens stay pinned; both annotated views report OS Dark / root Dark. This is not by itself proof of OS switching. See [06B](https://linear.app/nordkit/issue/NOR-44) for the separate manual check.

**Remaining geometry evidence:** at 100% zoom, 16px browser default and document root, capture 640 CSS px, Default, Resting. Record the environment line, both mode panels, all three heights, target and overflow. The breakpoint is 40rem. Neither 639 Compact nor 900 Default proves 640 Default, even though all expect 32px.

## Runtime and visual acceptance

- [06C](https://linear.app/nordkit/issue/NOR-45): panel loaded Inter 400/500/600 and DM Mono 400/500. Chrome Rendered Fonts independently shows network resources Inter-Regular_SemiBold (13 glyphs, 00:17:52) and DMMono-Medium (25, 00:19:01). Other weights were not individually inspected. Chrome menu and owner confirm 200% zoom; no visible clipping in the supplied samples. Earlier 320px specimen showed heading and helper wrapping.
- [06E](https://linear.app/nordkit/issue/NOR-42): owner confirmed keyboard and pointer checks including Tab skipping the disabled Title. Disabled view (00:03:31) dims the field without dimming the label or disclosure. Focused invalid (00:03:47) shows a separate outline, red edge and error text. Pressed disclosure loses elevation. Use Resting for live focus checks.
- Standard motion reported 0.15s / 0.15s; OS Reduce Motion at 639 Compact Resting reported 0s / 0s in both modes. These are reported durations, not frame timing. Editor animation suppression alone is not evidence.
- [06D](https://linear.app/nordkit/issue/NOR-43) records separate manual physical touch activation. Panel height alone cannot establish hit testing or edge coverage.

## Contrast evidence

Ratios to 1 from computed flat layers composited on an sRGB canvas. Resting samples: 639 Default and 639 Compact. Invalid samples: 639/640 Compact. Status text is on the popover, not matching solid fills.

| Sample | Light | Dark |
|---|---:|---:|
| Card helper | 5.57 | 5.97 |
| Primary button | 14.50 | 13.88 |
| Title input text | 15.13 | 14.77 |
| Resting outer edge against card | 3.90 | 5.90 |
| Invalid edge | 6.42 | 5.96 |
| Simulated invalid outline | 15.13 | 15.80 |
| Success / info | 5.36 / 6.83 | 8.88 / 6.52 |
| Warning / error | 5.03 / 6.42 | 10.00 / 5.96 |

Reported samples exceed the panel thresholds (text 4.5, edge/outline 3). No numeric placeholder result or live keyboard outline ratio. Gradients, shadows, antialiasing and group opacity are not assessed. Independent contrast verification remains open.

## Handoff

Review the missing panel evidence, cross-platform mapping and [distribution notices](../docs/references/tailwindcss.md) before sign-off. [06F](https://linear.app/nordkit/issue/NOR-41) approves contracts, not runtime integration. [NOR-37](https://linear.app/nordkit/issue/NOR-37) owns actual form submit/reset, validation associations, integrated keyboard navigation, loading, error and control reuse checks. No repeat of [Dialog](https://linear.app/nordkit/issue/NOR-36) required here.
