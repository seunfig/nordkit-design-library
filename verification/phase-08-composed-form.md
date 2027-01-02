# Phase 08 — First composed form (NOR-37)

**Accepted by the project owner** after the correction pass in Nordkit DL, Nordcraft branch `start`, Playground. Evidence includes Chrome captures with filenames dated 2027-01-02. This record summarizes the captures without publishing browser screenshots.

## Scope and reuse

The review compared the [pinned coss controls](https://github.com/cosscom/ui/tree/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/registry/default/ui) and [Create project example](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/registry/default/particles/p-card-1.tsx) with the authoring project.

| Issue | Accepted implementation | Evidence |
| --- | --- | --- |
| NOR-47 | Button | Shared Spark Core button wrapper; variant-specific pressed treatment and 2px focus ring with 1px offset. |
| NOR-48 | Card | Shared surface with separately spaced header, panel and footer. Foundations shows body-only, omitted header/footer and wrapping content in both themes. |
| NOR-49 | Input | Native control inside a bordered wrapper. The neutral 3px ring at 24% is distinct from Button focus. Foundations measures the wrapper, not the inner text box. |
| NOR-50 | Field | Label and help/error associations pass through Field context to Input. Required and invalid examples appear in both themes. |
| NOR-51 | Create Project | The form uses the shared Card parts, Field, Input and Button instances. Changes to those definitions apply without restyling the form. This is source evidence of reuse, not a separate mutation test. |

The form owns required-name validation, focus recovery and simulated submission. It omits Framework Select, pairs Cancel with Deploy instead of a full-width Deploy button, and adds loading, reset and success feedback. No backend, deployment or persistence is involved.

## Verification and limits

- Final Nordcraft validation: no outstanding errors or warnings in the changed files. Theme inventory notices were informational.
- Supplied Light/Dark Foundations samples: default controls measured 36px at 639px and 32px at 640px. The compact sample showed 28px. The 900px viewport at 200% browser zoom reported 32px controls, a 44px sample target and no detected overflow in either theme. Rendered-font panels showed network-loaded Inter SemiBold and DM Mono Medium.
- These are Foundations measurements, not final form screenshots. Simulated focus states and coss reference images are not live keyboard tests. Earlier captures may predate the final styling changes.
- The owner reported that everything worked after the interaction checklist covering button states, input focus and errors, empty submission, loading, success and cancellation. Final automated form captures at 639px Light and 640px Dark timed out. Acceptance relies on manual feedback, not an automated pass for every interaction.
- Contrast flags remain visible. This is not a WCAG certification, pixel-perfect comparison, cross-browser guarantee or proof of clean-project transfer. Transfer is tracked separately under NOR-38.
