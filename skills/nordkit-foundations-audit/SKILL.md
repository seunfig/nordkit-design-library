---
name: nordkit-foundations-audit
description: Trace Nordkit theme dependencies, Light and Dark aliases, font use and consumer naming collisions in Nordcraft. Use before or after foundation setup, without modifying the project.
---

# Audit Nordkit foundations

Use the [pinned workflow](../../docs/governance/README.md). For missing components or events see [transfer audit](../nordkit-transfer-audit/SKILL.md). Inspect only authorized evidence. Do not install, migrate, rename, overwrite, inject CSS, create branches or publish. Report findings in chat.

## Establish scope

Record project, branch, component revision, theme generation, active scope, available variants, source and consumer snapshots and any owner intervention. Separate editor canvas, page runtime and isolated previews. Flag unavailable evidence. Never substitute authoring screenshots for consumer measurements.

## Trace dependencies

1. Traverse actual component instances and conditional descendants. Collect distinct theme references from static styles, dynamic formulas, responsive rules, interaction states and canvas styles. Flag computed names that cannot be enumerated. Separate local custom properties, inherited runtime values and project tokens; include any global references used by local properties.
2. For each direct reference resolve the effective base plus overrides independently for Light and Dark. Follow every alias and nested expression to primitives. Track the active path per theme to catch cycles; reuse completed paths. Record fallbacks separately: a visible fallback is not a restored definition. Mark missing definitions, invalid chains, unsupported variants and unknown external injection distinctly.
3. Compare source and consumer chains. Count unique direct references, missing direct definitions, transitive-only dependencies and fully resolved roots separately. Do not invent a downstream graph when the source is unavailable. A candidate minimal palette is the union of reachable dependencies across themes and states, not the direct list. Do not claim safe omission without a controlled comparison.
4. For collision testing compare owner-provided clean and conflicting branches against their own pre-install snapshots. Identify same-name/same-value, same-name/different-value, changed alias targets, renamed references and overwritten consumer values. Check existing non-Nordkit consumers too. If conflicts exist, report affected uses and request a decision; never silently replace consumer values. Without before evidence mark preservation unknown.

## Verify actual output

- Distinguish font registration, token mapping, requested weight, network loading and actual rendered face. Use rendered-font evidence for the specific element. Do not assume every registered family is required by every control.
- Compare equivalent states in Light and Dark. For the Phase 09 Button reference check default height at 639px and 640px (36px and 32px respectively). Record viewport, zoom, pointer type and whether measuring the visual control or touch target. Check focus, disabled, loading, overflow and reduced motion only where evidence permits. A static capture cannot establish interaction.
- Missing validator warnings do not prove token resolution. When capture fails, leave visual output NOT VERIFIED.

## Return

Report `Token | Scope | Source chain | Consumer Light | Consumer Dark | Status | Evidence`, dependency totals, collision findings, fonts, measured output, limitations and the smallest next isolated check. Distinguish FAIL from BLOCKED and NOT VERIFIED.

**Regression case (09A owner report):** 43 direct Button references, zero matching project definitions, legacy theme, Inter registered, rendered face unknown. Expected: 43 missing direct definitions, no inferred transitive count, no proof of Inter transfer, no verified collision or visual pass. Recompute for every new target.
