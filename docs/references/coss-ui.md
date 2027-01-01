# coss UI reference for Nordkit · NOR-32

Proposed pin: [cosscom/ui at aede69db2617f2db280be19bc2628630eafe0517](https://github.com/cosscom/ui/tree/aede69db2617f2db280be19bc2628630eafe0517) · [unchanged mirror](https://github.com/seunfig/ui/tree/aede69db2617f2db280be19bc2628630eafe0517). Approval and merge of this record adopt the pin. Never follow a moving branch automatically. For an upgrade, review the source, examples, asset terms and acceptance checks together in a new PR.

## Nordkit typography

Use **Inter** for headings, body text, labels and controls in Cape and Nordcraft. Use **DM Mono** for code and other monospaced text. This intentionally replaces the coss preset’s Geist Mono. Check line wrapping and alignment with the Nordkit fonts loaded.

## What to compare

[Introduction](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/content/docs/%28root%29/index.mdx) distinguishes primitives, composed particles and API integrations. Use the current registry, not legacy Origin. Recreate the composition with editable Cape instances and functional Nordcraft components. React, Base UI and Tailwind are not runtime requirements. This is source review, not evidence of rendered parity.

[Styling](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/content/docs/%28root%29/styling.mdx): compare light and dark separately. Base radius is 0.625rem, not a universal corner size. Light borders/input edges use black at 8%/10%; dark uses white at 6%/8%. Check layered edge shadows against both page and card surfaces. Preserve separate ring, muted text, primary and destructive roles. Dimensions below assume standard Tailwind spacing and a 16px root; arrows mean base → sm and wider. Confirm against computed styles before freezing tokens.

### [Button](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/registry/default/ui/button.tsx) · [plain label example](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/registry/default/particles/p-button-1.tsx)

Centered medium label, optional icons, rounded border. Default, secondary, outline, ghost, link, destructive and destructive-outline. Heights xs/sm/default/lg/xl: 28/32/36/40/44 → 24/28/32/36/40px; matching square icon sizes. Coarse pointers get a minimum 44px target. Compare hover, pressed, keyboard focus (2px ring, 1px offset), disabled (64% opacity) and loading. Keep content width during loading; center the [status spinner](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/registry/default/ui/spinner.tsx) and block repeat activation. Test Space/Enter and accessible icon names. Native button by default, explicit submit only; defer arbitrary render substitution.

### [Card](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/registry/default/ui/card.tsx) · [Create project example](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/registry/default/particles/p-card-1.tsx)

Static rounded 2xl surface, subtle shadow and edge highlight. Header grid with semibold title, muted description and optional trailing action; flexible panel and footer. Start with 24px padding. With a panel, header bottom/footer top use 16px; drop adjoining panel padding where no divider exists. Check missing sections and wrapped title with action. The example combines fields, framework selector, submit and footer note; no live deployment. Defer CardFrame, tables and Select. Do not make the whole surface interactive by default.

### [Input](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/registry/default/ui/input.tsx) · [standalone text example](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/registry/default/particles/p-input-1.tsx)

Full-width bordered wrapper around the editable control. Outer sm/default/lg heights 32/36/40 → 28/32/36px including borders. Numeric size is native character width, not another visual size. Compare placeholder, typed value, autofill, disabled, focus-visible (3px ring), invalid and focused-invalid (destructive edge and ring). Standalone input needs an accessible name independent of its placeholder. Start with native text; defer file/search treatments and unstyled composition.

### [Field](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/registry/default/ui/field.tsx) · [name and helper example](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/registry/default/particles/p-field-1.tsx)

Vertical stack, 8px gap, medium label, linked Input, optional 12px muted description and destructive error. No named size variants. Check normal, disabled, invalid and corrected. In Nordcraft verify label click focuses the control, unique IDs across repeated instances, associated help/error text, invalid state and error removal. Base UI supplies behavior upstream; styling alone does not. Defer grouped items and custom validity APIs. Cape represents states, not live validation.

## Distribution checks

- Ship [the full MIT notice](coss-ui-LICENSE.txt) with every copy or substantial adaptation, including exported design or component bundles where applicable. [Original](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/LICENSE). This is not a license choice for Nordkit.
- Nordkit uses [Inter](https://github.com/rsms/inter/blob/353b61b9f4430d5f420d56605a6e7993e0941470/LICENSE.txt) and [DM Mono](https://github.com/google/fonts/blob/d50d12f162efc7bde4ce60f64b03949c56c9f317/ofl/dmmono/OFL.txt). Both projects use SIL OFL 1.1. For redistribution retain matching copyright and OFL text, keep fonts under OFL, respect reserved names for modifications and do not sell fonts alone. The [site font package](https://github.com/cosscom/ui/tree/aede69db2617f2db280be19bc2628630eafe0517/packages/ui/src/fonts) instead includes Cal Sans 2.010 and Paper Mono. No independent redistribution terms verified for those binaries; exclude them. Document any text metric differences.
- Spinner and Card example reference Lucide Loader2 and CircleAlert. [Lucide license](https://github.com/lucide-icons/lucide/blob/3a60c05e8923a2a8467d197a3d1d8ab0adc75ae1/LICENSE) combines ISC and MIT for listed Feather derivatives. Preserve the complete matching license including both notices if importing icons; check aliases and actual version before shipping.
- No images needed for these four examples. Exclude affectUI screenshots, marks and unverified media. No assets bundled here. Before importing any asset record its exact source/version, rights and notice location in the release; check both platform exports.
