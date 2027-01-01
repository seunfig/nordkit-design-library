# Tailwind CSS palette

[06A · NOR-39](https://linear.app/nordkit/issue/NOR-39) records Tailwind CSS v4.1.17, commit `e9c9c4f79db00a7a1dc7a3e2a13ced3b19f55555`.

- [Pinned palette source](https://github.com/tailwindlabs/tailwindcss/blob/e9c9c4f79db00a7a1dc7a3e2a13ced3b19f55555/packages/tailwindcss/theme.css)
- [Pinned upstream MIT license](https://github.com/tailwindlabs/tailwindcss/blob/e9c9c4f79db00a7a1dc7a3e2a13ced3b19f55555/LICENSE) · [local copy](tailwindcss-LICENSE.txt)

Nordkit grouped the primitive colors under `nk/palette`: white and black under base, plus 22 families with 11 shades each (50, 100–900 by hundreds, 950). The 14-token proof was expanded by 230 entries. Proposed alpha scales were excluded. The same primitive values are used in both modes. Semantic aliases, mixes and contrast treatments are separate from the upstream palette. See the [current inventory](../../verification/foundation-tokens.md).

The original review checked the key set and structure, not an automated value-by-value comparison with upstream. This record concerns the palette, not adoption of the Tailwind runtime.

## Distribution check

The MIT license requires the copyright and permission notices in all copies or substantial portions of the software. Retain the full Tailwind Labs, Inc. notice with applicable distributions. Before release, check that the shipped package or accompanying notices actually include it; this repository copy alone does not verify package contents or set Nordkit's own license.
