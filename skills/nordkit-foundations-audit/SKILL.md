---
name: nordkit-foundations-audit
description: Independently verify native Nordkit theme grouping, aliases, Light and Dark values, fonts, repeat setup and collision safety. Read-only.
---

# Audit Nordkit foundations

Use [governance](../../docs/governance/README.md) and authorized evidence only. Never install, migrate, edit, create branches, publish or share private snapshots. For Spark resolution use the [transfer audit](../nordkit-transfer-audit/SKILL.md).

## Full-theme check before Spark

1. Record project, branch, revision, approval scope, before/after evidence and intervention history. Inspect metadata, fonts and theme definitions separately. Legacy warning or untyped scheme: inventory only. DL TEST/start regression: 115 legacy values (90 colors, six shadows, ten sizes, nine weights), dark scheme, Inter, zero Nordkit names. A fonts-only full read can hide all 115. Missing baseline means preservation unknown.
2. Independently load the three JSON files at `62530c8d2a1b8fdf55b2f634450b43061a705d3b` in [the RC directory](https://github.com/seunfig/nordkit-design-library/tree/62530c8d2a1b8fdf55b2f634450b43061a705d3b/foundations/1.0.0-rc.1). Use only the decoding rules in [installer section 2](../nordkit-foundations-install/SKILL.md); never run its apply stage. Missing or truncated data blocks parity claims.
3. Split actual names on double dashes and compare the complete path set with decoded paths, including case. Expect one nk root with palette 244, color 40, type 15, space 14, shadow 8, radius 6, size 5, layout 3, border/focus/motion/opacity 2 each, input/effect 1 each. Verify all 22 scales plus base, and nested semantic groups. Report extra, missing, flattened and misplaced names even if total counts agree. Check the editor tree and style picker separately via owner evidence when inaccessible. Examples: nk → palette → neutral → 800; nk → color → action → primary-foreground; nk → space → 1-5; nk → type → family → sans. A page screenshot cannot prove grouping.
4. Compare every syntax, initial value, inheritance flag, description and explicit value in both modes. Check 345 unique names, 690 values, 38 unequal pairs, 16 descriptions, Light default and Light/Dark preferences. Compare aliases literally as well as recursively. Detect cycles using an active path per mode. Verify outline → popover in Light and outline → input surface in Dark, radius md → base minus 2px, and edge shadow direction. A fallback or computed match is not definition parity.
5. Compare font provider, family, type, URLs, weights and styles for all 23 registrations. Separate registration, loading and rendered face. Compare unrelated settings and package usage before and after, including mismatched fallback colors and references without fallbacks. No unrelated edits. Repeat a read-only comparison: zero proposed changes and no new commit required. Existing collisions must be reported, never repaired.

## Component checks after package setup

Traverse actual conditional instances. Include dynamic styles, interaction states, canvas, responsive rules and theme references inside local properties. Flag computed names and external injection. Distinguish missing direct definitions from missing transitive dependencies. Button regression: 43 direct, 13 transitive-only, 51 per mode and 56 combined at the audited source revision. Without a source graph do not infer indirect counts. Do not require Button for the pre-package audit.

Compare equivalent Light and Dark states, requested and rendered fonts, visual control vs actual touch target, zoom, pointer type, overflow, focus and reduced motion. At 639/640 CSS px check nominal default 36/32px separately from any 44px minimum. Never infer activation or source fidelity from validation or a still image.

Return `Check | Expected | Actual | Status | Evidence`, divergences by path and mode, blockers and next isolated check. Use PASS, FAIL, BLOCKED or NOT VERIFIED per check. Missing screenshots are not visual passes.
