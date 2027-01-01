# Foundations · NOR-46 · interim record · 2027-01-01

Original run: Nordcraft Kit `start` · [Playground → Foundations](https://start-nordcraftkit.nordcraft.site/playground) · [parent](https://linear.app/nordkit/issue/NOR-35). Live DOM readings displayed in editor captures, not production browser sign-off. OS Dark, root Dark, standard motion, non-coarse pointer. No keyboard or touch input synthesized. Browser and OS versions unknown.

## Follow-up: Nordkit DL

Nordcraft `start` showed no differences from `main`. Both contain `watchFoundations`, `nk-foundation-checks` and `nk-foundation-preview`. This establishes current parity, not the original edit branch. The preview is mounted in the Foundations section of `nk-playground`.

The 640 Default and 639 Compact capture attempts yielded no readable panel values for transcription. Do not fill either row from expected sizes. For a repeatable check:

1. Use Resting at 100% zoom with a 16px browser default and 16px document root. The media query uses 40rem; record any different font settings.
2. At 639 and 640 CSS px, run both densities without changing state. Confirm the panel's reported viewport and density, not just the editor width. Both missing cases expect 32px, so a height alone cannot identify the case.
3. Save the environment line and both mode reports. Record all three actual heights, target height and sampled overflow separately. Compare each density across widths. Keep the simulated invalid run separate.

## Structural review

[06A](https://linear.app/nordkit/issue/NOR-39) accepted 244 primitive colors, excluding proposed alphas. [06B](https://linear.app/nordkit/issue/NOR-44) records 25 neutral preset roles in two modes, coss aede69db2617f2db280be19bc2628630eafe0517 (dark background/popover 5%/2% rather than website 4%/4%). Light fallback and light preference, Dark dark preference. Supporting text is an additional semantic treatment, not a preset change. Earlier inventory: [14 typography tokens](https://linear.app/nordkit/issue/NOR-45), [28 lengths](https://linear.app/nordkit/issue/NOR-43), [12 interaction tokens](https://linear.app/nordkit/issue/NOR-42). Keep palette colors stable, vary semantic aliases, use stronger foreground outline alongside the ring. Preserve the path when mapping grouped names (e.g. Nordcraft `--nk--color--surface--foreground` → reference `nk/color/surface/foreground`); no Cape synchronization verified. [06F](https://linear.app/nordkit/issue/NOR-41) covers composition contracts, not runtime acceptance. Measurement action, panel, specimen and playground validated cleanly.

## Geometry and visual evidence

Outer CSS heights, both Light and Dark. The specimen uses one border box. Disclosure uses a centered transparent child for a measurable target. Height does not establish physical activation. Only transcribed readings count as measured here.

| Width | Density | Expected | Title / disclosure / reusable input | Target |
|---|---|---:|---|---:|
|639|Default|36|36 / 36 / 36|44|
|640|Default|32|confirm in browser|—|
|639|Compact|32|confirm in browser|—|
|640|Compact, simulated invalid|28|28 / 28 / 28|44|

No sampled overflow reported for the two recorded combinations. Stacked samples near 40rem. Loaded face inventory: Inter 400/500/600, DM Mono 400/500. Not proof of glyph selection.

## Contrast evidence

639 default, resting unless specified. Approximate sRGB ratios from computed flat layers composited on canvas, not pixels or a WCAG audit. Text threshold 4.5, edge/outline 3. No gradients, shadows or antialiasing measured. Status text is on the popover, not on matching solid fills.

| Sample | Light | Dark |
|---|---:|---:|
|Card helper|5.57|5.97|
|Primary button|14.50|13.88|
|Title input text|15.13|14.77|
|Input outer edge against card|3.90|5.90|
|Success / info|5.36 / 6.83|8.88 / 6.52|
|Warning / error|5.03 / 6.42|10.00 / 5.96|
|Simulated invalid outline at 640 compact|15.13|15.80|

## Outstanding evidence

Record device, browser, width, mode, input method and observed result. Use Resting for interactions. Check OS Light and Dark against root (the two panels remain pinned), inspect Rendered Fonts on heading and code, zoom to 200%, Tab and Shift+Tab through Title and disclosure, toggle with Enter, Space and pointer, verify disabled skipping and invalid focus, compare motion with OS Reduce Motion on/off. Editor snapshots suppress transitions; 0s here is not evidence. Tap both target edges on a coarse device. No repeat of [Dialog](https://linear.app/nordkit/issue/NOR-36) needed.

[08](https://linear.app/nordkit/issue/NOR-37) retains actual form submit/reset, validation associations, loading, error and control reuse checks. Review cross-platform inventory and Tailwind provenance/notice obligations before distribution. No release or foundation closure implied.
