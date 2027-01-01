# Component and particle inventory · revision 1

[Audit and evidence limits](README.md) · [56 component documents](https://github.com/cosscom/ui/tree/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/content/docs/components) · [Particle directory](https://github.com/cosscom/ui/tree/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/registry/default/particles) · [Registry](https://github.com/cosscom/ui/tree/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/registry)

Each slug resolves to `<slug>.mdx`. IDs identify source filenames `p-<slug>-<id>.tsx`, not guaranteed published manifests. A dash means no same-prefix file, not no examples. Navigation is a particle-only prefix. To reproduce in a checkout, run `git ls-tree --name-only aede69db2617f2db280be19bc2628630eafe0517:apps/ui/registry/default/particles` and group by removing only the final numeric suffix and extension. Never infer contiguous IDs from the largest number.

**Index drift:** compared with the skill's 508 entries, the directory adds Avatar 15–21, Composer 1–13, Drawer 15, Radio Group 10 and Select 24. This gives 531 source files across 55 prefixes. File presence does not prove registry publication.

Key anatomy, variant axes and states below are a review map, not an exhaustive prop or package manifest. Dependencies include behavioral and composition relationships, not necessarily direct imports. **S** = installed Spark family to inspect (prefix sc-), **N** = native semantics or styling, **C** = compose existing parts, **D** = defer unsupported or unproven behavior. Treat all routes as recommendations; inspect actual contracts before implementation. All interactive rows also require keyboard, focus-visible, disabled where supported and accessible-name checks.

| Doc slug | Particle IDs | Anatomy, variations and state checks | Candidate owner / dependencies |
| --- | --- | --- | --- |
| accordion | 1–4 | Item, trigger, panel; single/multiple expanded array | S accordion; check collapse policy |
| alert | 1–7 | Title, description, action; neutral/info/success/warning/error | N status semantics by urgency; C Button |
| alert-dialog | 1–2 | Trigger, popup, title, description, header, footer, close; bare footer, cancel/confirm | S alert-dialog + Button; no extra panel |
| autocomplete | 1–16 | Input, popup, grouped collection, item, empty; three sizes, async suggestions, free text | D editable list behavior; Input and Scroll Area alone insufficient |
| avatar | 1–21 | Image, fallback, group/count; first/last stacking, failed image | S avatar + C masked group |
| badge | 1–20 | Label/icon/count; three sizes, outline, secondary, destructive and status tones | N text; C link or Checkbox when interactive |
| breadcrumb | 1–7 | List, links, separators, current page, ellipsis | N navigation; C Menu for overflow |
| button | 1–24, 26–41 | Label/icon, Spinner; five sizes, seven variants, pressed/loading | S button or N button/link; preserve one host |
| calendar | 1–25 | Month navigation, grid, day; single/multiple/range, disabled days | D DayPicker 10 equivalent; locale and keyboard grid |
| card | 1–11 | Header/title/description/action, panel, footer; framed or standalone, optional sections | N surface; C Frame and controls |
| checkbox | 1–5 | Control, indicator; checked, mixed, invalid | S checkbox + Field |
| checkbox-group | 1–5 | Parent and children; nested, partial, disabled items | C Checkbox + Fieldset; group owns values |
| collapsible | 1 | Trigger, panel; open/closed | S collapsible |
| combobox | 1–20 | Input, list, empty, grouped options, chips; three sizes, single/multiple | D searchable selection; not plain Select |
| command | 1–2 | Dialog, search, grouped collection, highlighted action, empty | D until Autocomplete + Dialog work together |
| composer | 1–13 | Editor, actions, submit, suggestion popup; text/rich, sending | D rich editing and mention handling; C Textarea + Button for plain text |
| context-menu | 1–8 | Pointer trigger, popup, links/actions, checks, radios, submenus; long press | S context-menu; test keyboard equivalent |
| date-picker | 1–9 | Button, popup, Calendar; preset, range, clear | D Calendar; C Popover + date formatting |
| dialog | 1–6 | Trigger, popup, header, title, description, panel, footer, close; nested, scrolling | S dialog + C Button and Scroll Area |
| drawer | 1–15 | Edge popup, handle, panel, footer; swipe, snap, inset/straight | S bottom-sheet candidate only; D other edges and unverified gestures |
| empty | 1 | Media, title, description, content; with/without action | N structure + C Button |
| field | 1–18 | Label, control, help, validity, error; required, disabled, invalid | N associations + C slotted control; form owns policy |
| fieldset | 1 | Legend and fields; group disabled | N fieldset + Field |
| form | 1–2 | Fields, submit, errors; native or schema example, pending | N form; caller owns layout and validation, no required Zod port |
| frame | 1–4 | Header, title, description, panels, footer; stacked/separated | N layout + C Collapsible or Table |
| group | 1–20, 22–23 | Controls, text, separator; horizontal/vertical, nested, focus seams | C Button/Input with separator between controls |
| input | 1–19 | Wrapper and input; three sizes, placeholder, autofill, invalid | N input + C Field; separate numeric character width |
| input-group | 1–24, 26–29 | Addon, text, input or textarea; focused, disabled actions | C Input/Textarea + ordinary Button |
| kbd | 1 | Key or chord; static shortcut text | N kbd; does not register shortcuts |
| label | — | Text and associated target; disabled context | N label; prefer Field in forms |
| menu | 1–9 | Trigger, popup, group, item, link, radio/check, subpopup; destructive | S dropdown; separate navigation and action |
| meter | 1–4 | Label, value, track, indicator; bounded reading | N meter, not progress |
| number-field | 1–11 | Input, increment/decrement, scrub area; three sizes, limits | N basic number; D locale parsing and scrubbing |
| otp-field | 1–4, 6–10 | Root, digit inputs, separator; mask, validation, paste, focus | D multi-slot; match length, label root, test autofill |
| pagination | 1–3 | List, links, previous/next, ellipsis; current and boundaries | N navigation + C link treatments; route owns page |
| popover | 1–4 | Trigger, popup, title, description, close; side/align, dismissal | S popover; test anchor and portal |
| preview-card | 1 | Trigger, preview popup; hover/focus, placement | D delayed preview behavior; inspect Popover, not a tooltip clone |
| progress | 1–3 | Label, value, track, indicator; default bar or composed, unknown duration | S progress-bar; verify indeterminate semantics |
| radio-group | 1–10 | Radios, labels, descriptions; single selection, card treatment | S radio-group + Fieldset |
| scroll-area | 1–5 | Viewport, bar, thumb, corner; fade, fill, gutter, containment | N overflow; C overlay-specific Spark areas, not general replacements |
| segmented-control | — | Items and indicator; three sizes, checked/current/pressed | C Radio Group, links or Toggle Group by intent |
| select | 1–24 | Trigger, value, popup, grouped options; three sizes, clear, alignment | S select; pass item identities and labels separately |
| separator | 1 | Rule; horizontal/vertical, decorative vs semantic | S separator or N rule |
| sheet | 1–3 | Trigger, popup, header, panel, footer, close; side and open state | C Dialog + edge styling; no implied swipe |
| skeleton | 1–2 | Placeholder shapes; loading to content, reduced motion | N presentation; parent announces busy state |
| slider | 1–23 | Track, indicator, thumbs, value; vertical/horizontal, range, dragging | S slider; test change vs commit, name each thumb |
| spinner | 1 | Status icon; standalone or inline busy | N status; Lucide upstream, avoid duplicate announcements |
| switch | 1–9 | Track and thumb; on/off | S switch + Label |
| table | 1–8 | Header, body, rows, cells, footer; default/card, hover | N table + C Frame; no implied data grid |
| tabs | 1–15 | List, tab, indicator, panel; three sizes, default/underline, active | S tabs + shared Segmented Control treatment |
| textarea | 1–15 | Multiline control; three sizes, readonly, counter, invalid | N textarea + C Field |
| toast | 1–13 | Provider, region, message, action, close; stacked, anchored, pending, undo | S toast; D anchored/dedup until verified |
| toggle | 1–8 | Pressable button; three sizes, outline, pressed | S toggle, not a group item |
| toggle-group | 1–9 | Items; single/multiple, orientation, disabled item | S toggle-group; check array contract |
| toolbar | 1 | Action set, controls, separators; roving focus | S toolbar + C Toggle/Button/Select |
| tooltip | 1–4 | Provider, trigger, popup; grouped delay, hover, focus, Escape | S tooltip; keep name on trigger |

Additional source prefix: `p-navigation-1` through `p-navigation-3`. Check actual links and current-page behavior before reusing segmented styling. Do not create a new primitive just because a particle prefix exists.

## Composition probes

- [Project card](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/registry/default/particles/p-card-1.tsx): the index describes header/footer but source includes Form, Field, Input, Select and Button. Discover nested dependencies before estimating scope.
- [Field](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/registry/default/particles/p-field-1.tsx): label, editable Input and description. Test repeated instances for unique associations; do not hardwire text input into Field.
- [Download and cancel](https://github.com/cosscom/ui/blob/aede69db2617f2db280be19bc2628630eafe0517/apps/ui/registry/default/particles/p-button-40.tsx): Group, status, Spinner, separator, Tooltip, cancel Button and Toast. The progress and outcome are simulated; the operation belongs to the caller, not Button. Test cancellation and late completion without announcing success twice.
- Discovery leads from the skills index: `p-field-18` whole form, `p-drawer-12` responsive overlay, `p-toggle-8` bookmark feedback. Inspect source before adoption; these descriptions are not behavioral tests.
