# Foundations · [NOR-46](https://linear.app/nordkit/issue/NOR-46)

Review record · 2027-01-02 · [Parent NOR-35](https://linear.app/nordkit/issue/NOR-35). Sampled results, not release approval or a WCAG audit.

## Scope and structure

The [original Nordcraft Kit run](https://start-nordcraftkit.nordcraft.site/playground) on `start` used editor captures of live DOM readings on 2027-01-01. Follow-up: [Nordkit DL `start` → Playground → Foundations](https://start-nordkitdl.nordcraft.site/playground), owner screenshots and linked manual acceptance records. Browser and OS versions were not recorded. No input was synthesized in the editor.

Nordkit DL `start` matched `main` at review, not proof of the original edit branch. Validation found no issues in `watchFoundations`, `nk-foundation-checks`, `nk-foundation-preview` or `nk-playground`. See the [token inventory, aliases and source differences](foundation-tokens.md).

## Geometry and visual checks

[06D evidence](https://linear.app/nordkit/issue/NOR-43). Outer CSS heights in both pinned modes, including borders. Title uses one border box. Disclosure is native, not the reusable Button. Target measures its centered transparent child, not all controls. Panel readings used a non-coarse pointer.

| CSS viewport | Density and state | Expected | Title / disclosure / UI input | Target | Sample overflow | Source |
|---:|---|---:|---|---:|---|---|
| 639 | Default, resting | 36 | 36 / 36 / 36 | 44 | No | Original panel and [repeat](https://editor.nordcraft.com/cdn-cgi/imagedelivery/ZIty0Vhmkm0nD-fBKJrTZQ/4e1dfc04-3bd3-4074-c8e2-7250b777e000/public) |
| 640 | Default, resting | 32 | 32 / 32 / 32 | 44 | No | [Light shell](https://editor.nordcraft.com/cdn-cgi/imagedelivery/ZIty0Vhmkm0nD-fBKJrTZQ/df52b1af-40b4-4418-f34f-0f7184e4d400/public) · [Dark shell](https://editor.nordcraft.com/cdn-cgi/imagedelivery/ZIty0Vhmkm0nD-fBKJrTZQ/540916b7-e992-4925-d037-327bd49a9400/public) |
| 639 | Compact, resting, reduced motion | 32 | 32 / 32 / 32 | 44 | No | Jan 2, 00:02:08 |
| 639 | Compact, simulated focused invalid | 32 | 32 / 32 / 32 | 44 | No | Jan 1, 23:56:01 |
| 640 | Compact, simulated focused invalid | 28 | 28 / 28 / 28 | 44 | No | Original panel |
| 900 | Default, resting, Chrome 200% | 32 | 32 / 32 / 32 | 44 | No | Jan 2, 00:20:30 and unobstructed view |

**Geometry passes for all four width/density combinations.** Across the 40rem breakpoint each measured control drops by 4px in both modes. The Default canvas captures report standard motion, OS Dark and root Dark; browser zoom and document font size are not independently visible. Compact comparison uses the same simulated invalid state at both widths, not a 640px Resting test.

The stacked 639/640px samples and side-by-side 1820px Compact samples show wrapping and separation between modes. At 1820px the playground shell changes while the specimens stay pinned; both annotated views report OS Dark / root Dark. This is not by itself proof of OS switching. See [06B](https://linear.app/nordkit/issue/NOR-44) for the separate manual check.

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

Independent token spot check, not a second browser run: neutral 800, 50 and 100 have zero chroma and OKLCH lightness 0.269, 0.985 and 0.970. Cubing lightness and encoding to 8-bit sRGB gives gray channels 38, 250 and 245. Their linearized luminances are approximately 0.01938, 0.95597 and 0.91310. Dividing the lighter luminance plus 0.05 by the darker plus 0.05 reproduces both primary button ratios and 15.13 for neutral 800 on white.

Reported samples exceed the panel thresholds (text 4.5, edge/outline 3). No numeric placeholder result or live keyboard outline ratio. Gradients, shadows, antialiasing and group opacity are not assessed. The spot check does not independently verify composited edges or status colors.

## Closure review and handoff

Recommend accepting the sampled foundation record for handoff. [06A](https://linear.app/nordkit/issue/NOR-39) covers the 244 primitives within the current 339-token inventory. The linked 06B–E records and panel results address the previously missing runtime checks. [06F](https://linear.app/nordkit/issue/NOR-41) approves contracts, not runtime integration. [NOR-37](https://linear.app/nordkit/issue/NOR-37) owns actual form submit/reset, validation associations, integrated keyboard navigation, loading, error and control reuse checks. No repeat of [Dialog](https://linear.app/nordkit/issue/NOR-36) required here.

Keep the contrast limitations above explicit. Cross-platform names are mapped by convention, not verified against Cape. [Tailwind provenance and MIT notices](../docs/references/tailwindcss.md) are recorded; confirm inclusion in applicable shipped artifacts before distribution. This recommendation does not close Linear issues or authorize a release.
