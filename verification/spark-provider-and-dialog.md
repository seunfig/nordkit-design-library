# Spark provider and dialog — 2027-01-01

[NOR-36](https://linear.app/nordkit/issue/NOR-36) · Nordcraft Kit, `start`, [Playground](https://start-nordcraftkit.nordcraft.site/playground), Dialog view, Light. Installed Spark Core label 1.4.4 per NOR-36; no comparison with 1.5.0. Five manual screenshots, not automated tests. Browser version and OS not recorded. Times from filenames; logs display newest first.

## Initial two-panel run

Both panels used the [same provider](../docs/architecture/spark-playground.md). The left trigger and close used Spark Button directly. The nested and right triggers used Nordkit Button.

| Action | Observed result |
| --- | --- |
| Open with Spark | Trigger click → `isOpen=true` → open transition ended. Dialog and backdrop visible. |
| Open nested dialog twice | Two nested clicks; no nested open change or second dialog visible. |
| Close the Spark dialog | Close click → `isOpen=false` → close transition ended. Backdrop and dialog gone. |
| Open with Nordkit five times | Five clicks, no open change or visible dialog. |

![22:22:42 — Spark dialog and backdrop after open](https://imagedelivery.net/ZIty0Vhmkm0nD-fBKJrTZQ/05063a7a-08b4-4726-47b5-0648cb885a00/public)

![22:22:59 — two nested clicks with only the original dialog visible](https://imagedelivery.net/ZIty0Vhmkm0nD-fBKJrTZQ/4c0481b2-f8f5-4f64-48eb-4be78ba25600/public)

![22:27:10 — direct Spark close sequence and five Nordkit clicks](https://imagedelivery.net/ZIty0Vhmkm0nD-fBKJrTZQ/9b806adf-87c6-4d09-d334-4026b2f59000/public)

## Four-panel isolation and retest — [NOR-52](https://linear.app/nordkit/issue/NOR-52)

Compare A–D under one provider. Open a parent, try its nested trigger, close the nested dialog if open, then close the parent. Compare the rendered trigger and state changes, not just clicks.

| Parent trigger | Before | After |
| --- | --- | --- |
| A · Direct Spark | Parent opened and closed | Parent open and close logged |
| B · Span around Spark | Parent worked; nested click only | Nested open/close, then parent close |
| C · Minimal component around Spark | Parent worked; nested click only | Nested open/close, then parent close |
| D · Nordkit Button | Anchor without href, no ID or dialog ARIA, clicks only | Button with ID and dialog ARIA; nested open/close, then parent close |

**Cause:** Nordkit selected link mode without a destination, bypassing Spark Button. The span and minimal component both worked before the fix. The [corrected contract](../docs/architecture/button-composition.md) requires a nonblank destination for link mode. No provider change or dialog-specific Button handler was needed.

![22:36:44 — D is an anchor without href; A–C are buttons](https://imagedelivery.net/ZIty0Vhmkm0nD-fBKJrTZQ/aaaa5cbe-4987-447d-b4e1-21eba60fe600/public)

![22:46:02 — all four buttons show IDs and ARIA; B–D include nested state changes](https://imagedelivery.net/ZIty0Vhmkm0nD-fBKJrTZQ/35e22450-1bfb-4570-83a8-eccb65d69f00/public)

After interaction, D shows `aria-controls`, `aria-expanded=false` and `aria-haspopup=dialog`. The nested log shows `isOpen=true`, open completion, close click, `isOpen=false` and close completion. The parent close follows. Earlier parent opening lines are outside the visible log; reaching the nested control demonstrates parent access. This is not an exact event count or full payload trace.

The captures do not verify listener timing, live ARIA target validity, keyboard/focus behavior, scrolling, positioning, cleanup, portal themes, disabled/loading states, visual variants, link navigation or other primitives. See [NOR-53](https://linear.app/nordkit/issue/NOR-53).
