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

## NOR-52 — Button inspection, not activation tests

- Action mode passes disabled or loading to Spark and guards click forwarding. Spark can prefer a supplied trigger-context disabled value. Verify the rendered disabled state and absence of dialog opening, not just absence of a forwarded click.
- Only a nonblank destination selects an anchor. Disabled links omit the destination and suppress forwarding. Loading alone does **not** disable navigation. Confirm intended link behavior before changing it.
- At 375px the combined disabled/loading scenario showed a centered spinner and the outline link showed a bordered label. These are resting-state spot checks only. Still exercise pointer and keyboard activation, real navigation and the remaining variants before milestone sign-off.
