# Dialog lifecycle and Button follow-up

Nordcraft Kit `start` · [Playground](https://start-nordcraftkit.nordcraft.site/playground) · [NOR-53](https://linear.app/nordkit/issue/NOR-53) · [Light click evidence](spark-provider-and-dialog.md)

## D — Nordkit Button

The tester reported all 12 checks passed in the guided manual run. These are not automated results or conclusions from the five Light screenshots. Browser and OS versions were not recorded.

| Reproduction | Reported outcome |
| --- | --- |
| Tab to Open with Nordkit; try Enter and Space separately | Both open the dialog |
| Cycle Tab and Shift+Tab | Focus stays within the active dialog in both directions |
| Open nested dialog; press Escape twice | One layer closes per press; focus returns to the nested trigger, then the parent trigger |
| Click outside the parent | Parent dismisses |
| Scroll with both layers, after closing the child, then after closing the parent | Background stays locked until final dismissal; scroll check line reachable afterward |
| Switch Light/Dark from inside the nested dialog | Both dialogs and the page follow the theme |
| Repeat five times; switch to Foundations and back | No visible duplicate behavior, stale overlays or stuck scrolling reported |

This checks observable behavior, not listener counts, teardown while open, portal DOM placement or WCAG conformance.

## A — Direct Spark: Passed

The tester confirmed both manual runs separately from the Nordkit run.

| Starting theme | Result | Evidence |
| --- | --- | --- |
| Light | Passed | Manual confirmation; Light click logs show `onOpenChange` with `isOpen=true` then `isOpen=false` and completed transitions |
| Dark | Passed | Manual confirmation; no separate Dark trace attached |

Both runs covered Enter and Space, Tab and Shift+Tab containment, nested opening and positioning, Escape and focus restoration, outside dismissal, scroll locking and restoration, switching themes while open and five consecutive open/close cycles. The five historical Light screenshots are not full payload traces or exact counts for these runs.

## NOR-36 — installed provider and Dialog contract

Source inspection, Spark Core labelled 1.4.4. Mount one `nk-provider` around the page. Its `sc-provider` tracks open modals and coordinates body overflow and scrollbar compensation. It does not own page navigation, application state or theme selection. The manual portal theme result applies to this fixture, not every portal.

- `sc-dialog-root` accepts open, default-open and modal. The proof controls open from the boolean `isOpen` in `onOpenChange`, not from clicks. The portal wraps the overlay; content exposes role, labelling, description and autofocus options. Outside click, Escape and transition events belong to content. The logs capture transition completion, not full native event payloads.
- Spark Button renders its ID and registers that same ID on load with trigger and close contexts. Trigger context supplies dialog ARIA and can override disabled. Dialog close uses a separate close context. The corrected [action branch](../docs/architecture/button-composition.md) restores this path without a Nordkit dialog handler or provider change. No new composition ADR needed for this correction.

## NOR-52 — Button view, Light manual regression

[Button counters and open snapshot](https://imagedelivery.net/ZIty0Vhmkm0nD-fBKJrTZQ/2d7e3cc5-35d3-48e7-89b7-6f54300e6c00/public). The tester confirmed two intentional activations per enabled control.

| Check | Result |
| --- | --- |
| Enabled action, enabled jump link and each of seven variants | Two clicks each. The link counter alone does not establish the scroll destination. |
| Disabled and loading actions, disabled link | Zero clicks. Tester confirmed Tab from Enabled skipped both blocked actions and reached Jump to triggers. |
| Enabled dialog trigger | Two clicks, two opens, two closes. While expanded, the controlled ID resolved to a dialog; popup type dialog. After dismissal expanded was false and the target was absent. |
| Disabled and loading dialog triggers | Native disabled true, zero clicks, opens and closes; no controlled ID before first open. |
| Nested Nordkit in D | [Retest log](spark-provider-and-dialog.md) shows one nested click, one open change and one close change followed by parent dismissal. Separate from the two parent cycles. |

Only nonblank destinations select an anchor. Disabled links omit href and suppress forwarding; loading alone does not block navigation. At 375px the combined disabled/loading spinner and outline link were visually checked. An earlier editor preview reported native disabled false on standalone actions; the manual focus and activation results establish behavior, not a new DOM reading for those two controls. No duplicate effects were observed. Private listener timing, nested live ID matching and compatibility beyond this Dialog composition were not measured.
