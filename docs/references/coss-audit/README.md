# coss → Nordkit architecture audit · revision 1

**Decision proposed:** use coss as the visual and composition reference, not a runtime or a list of APIs to clone. Start with a labelled field and an explicit submit action inside a Card. Resolve the Spark version discrepancy before committing to interaction contracts. No adapter, migration or dependency change is authorized by this document.

[Family and particle inventory](inventory.md) · [First-slice evidence and licenses](../coss-ui.md) · [Pinned source tree](https://github.com/cosscom/ui/tree/aede69db2617f2db280be19bc2628630eafe0517/apps/ui)

Scope: component documentation and filename census, selected source and particle reads, public package inspection. Not a line-by-line review of every implementation or runtime proof. Inventory rows are design inputs, not claims that components exist in Nordkit. Treat linked live sites as supplementary: they can move independently of the pin.

## What the documentation changes

All overview pages resolve under [the pinned docs](https://github.com/cosscom/ui/tree/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/content/docs/%28root%29).

| Page | Implication for Nordkit |
| --- | --- |
| Introduction | A primitive owns a reusable interaction or surface. A particle arranges primitives for a task. An API-backed atom adds integration. The last belongs outside the visual library. |
| Get Started | The upstream preset, shadcn registry and Tailwind v4 describe source distribution. Trace dependencies; do not execute React setup in the editor. |
| Styling | Preserve semantic foreground pairs, edge opacity, inset shadows and focus roles separately. Test portal stacking and scrolled mobile backdrops rather than transplanting framework layout rules. |
| [Radix migration](https://coss.com/ui/docs/radix-migration) | Map responsibilities rather than swapping names. Prefer Panel for body and Popup for overlay. Menu actions are not links. Never invent an AlertDialogPanel by analogy with Dialog. |
| Skills | Use progressive discovery and inspect the real particle, not a prompt-generated substitute. React agent activation does not imply Nordcraft activation. |
| Changelog | Apr 17: Form no longer owns layout. Jul 31: scroll containment opt-in. Oct 18: Avatar group uses transparent clipping. Oct 20, 2026: Tabs shares Segmented Control styling; the underlying radio, link or toggle still determines semantics. Do not import removed indicator parts. |
| Roadmap | Origin is historical. Future particles and integrated atoms are not current dependencies. |
| Chat and hooks | Conversation, messages and Composer are a separate interface. Application owns membership, authorization, persistence and message data. Test scroll anchoring, replies and virtual keyboards. Treat media-query and clipboard hooks as capabilities, not components; handle missing clipboard permission and use CSS for purely visual breakpoints. |

## Discovery for a future adapter

1. Use [llms.txt](https://coss.com/ui/llms.txt) for discovery and the [official coss skill](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/skills/coss/SKILL.md) for vocabulary and composition. Read the relevant primitive guide, MDX and exact component exports. Validate claims against implementation and dependencies before adopting a contract.
2. Search [coss-particles](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/skills/coss-particles/SKILL.md) by intent. Its generated index reports **508 examples in 54 types**, but omits Composer while the source directory contains it. Do not assume a manifest at the live registry matches this pin. Match the ID to `registry/registry-particles.ts`, its actual source and imports. Check `registry/registry-ui.ts` separately for component dependencies; distinguish runtime, styling, optional examples and third-party assets. A registry item need not have a dedicated docs page.
3. Compare candidate public Nordkit components first, then public Spark contracts and native semantics. Record responsibility, versions, choice, reason, owner, dependency IDs, evidence and gaps. Preserve a pinned example ID, not a moving URL. Recheck notices before copying anything. Do not install either skill in this audit.
4. For upgrades, diff the docs, source, registry metadata, changelog and license at both revisions. Recount files, recheck state shapes, rerun representative interactions and require review before changing pins.

## Behavioral translation

- [Composition](https://base-ui.com/react/handbook/composition): React render substitution merges behavior onto a single host. In Nordkit first verify one actual focusable target receives its accessible name, events, state and focus. A slot alone is not equivalent. Reject button-in-button, competing listeners and separate tab stops for a single action.
- [Dialog](https://base-ui.com/react/components/dialog): keep modal open state with one owner. Test initial focus, tab containment, topmost Escape, dismissal policy and focus restoration when a menu opens a dialog. Keep the header outside a form wrapping panel and footer; test scrolling with a persistent submit action.
- [Field](https://base-ui.com/react/components/field): label, description, errors and validity must describe the actual control. Use unique IDs. Test native constraints, delayed errors, correction, reset and multiple instances. Do not duplicate client and server validation announcements.
- [Select](https://base-ui.com/react/components/select) vs [Combobox](https://base-ui.com/react/components/combobox): keep option identity, display label, highlighted item, query and committed value distinct. Supply labels before initial render. Model clear explicitly. Free typing, selection and command execution are separate responsibilities. Test empty, disabled, async reorder, stale responses and keyboard commit.
- For controlled state, the parent supplies the current value and accepts or rejects a change request. For uncontrolled state initialize once from a default. Do not mirror both. Verify clear, reset, external changes and emitted payloads. A change is not necessarily a commit.

## Installed Spark evidence and unresolved decisions

[Authoring project, start branch](https://editor.nordcraft.com/projects/b82c24dd/branches/start/components/Homepage) · [workflow reference](https://github.com/seunfig/nordcraft-skills/blob/14209ce495fa3af65b7ae7c66f27eac0ff3b1caf/WORKFLOW.md). At inspection, 152 component files matched `sc-*` under sparkcore, including helper parts. This is not a count of independent controls. The installed `sc-version` displays **1.4.4**, while the workflow targets **1.5.0**. A display string is not package metadata. Confirm the installed release in the package manager, compare required public contracts, then approve compatibility or a separate upgrade. Do not upgrade automatically or use private helpers.

| Inspected candidate | Difference or required proof |
| --- | --- |
| sc-button | Declared type example is submit; coss defaults to a non-submitting button. Set type explicitly. Inspect trigger/close context and ensure a single click. |
| sc-accordion-root | Type and collapsible options differ from coss multiple flag. Value-change example carries an array. Verify single, empty and multiple values. |
| sc-dialog-root | Open/default-open and modal inputs; open change carries isOpen. Check controlled dismissal and nested focus. |
| sc-select-root | Single/multiple mode, separate value, focus and open events. Inspect value vs values; do not send the highlighted option as a selection. |
| sc-slider-root | Separate change and commit events show array payloads. The migration guide recommends arrays; [pinned Slider](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/registry/default/ui/slider.tsx) normalizes scalars for thumb rendering but forwards original values to the root. Test one and two thumbs before freezing any API. |
| sc-tabs-root | Manual activation, orientation and selection are distinct from indicator styling. Test arrows and Enter. |
| sc-toast-provider | Duration and swipe direction do not establish anchored placement, promise management or deduplication. Verify region and announcement behavior separately. |

## First demonstration and acceptance

Keep **Inter** for interface text and **DM Mono** for code. Compare compact control heights 28/32/36px with base 32/36/40px for small/default/large Button and Input. Keep coarse-pointer target size separate. Do not force optical Tabs sizing into this scale. Preserve both themes and test 200% zoom, reduced motion, contrast, text wrapping and keyboard focus.

Adapt `p-card-1` deliberately: Card owns header/panel/footer spacing; native form owns submission; Field links Input to help and errors; Button explicitly submits and displays busy state without resizing. Defer the original framework Select, external deployment and extra icons. The form owns draft, validation policy, request, failure and retry. A second implicit submit while busy must not start another request. Test empty, invalid, corrected, pending, rejected and successful paths. Cape should show editable instances for each visual state; Nordcraft must prove live semantics. Record rendered comparisons, keyboard/pointer results, emitted values and architecture inspection separately. None of these runtime tests have been run here.
