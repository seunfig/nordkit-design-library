# Spark provider and dialog — 2027-01-01

[NOR-36](https://linear.app/nordkit/issue/NOR-36) · Nordcraft Kit, `start`, [Playground](https://editor.nordcraft.com/projects/nordcraftkit/branches/start/components/nk-playground?mode=play) (`/playground`), Dialog view, Light. Installed Spark Core label 1.4.4 per NOR-36; no comparison with 1.5.0. Evidence: three supplied screenshots from one manual run, not an automated test. Browser and OS not recorded.

Both panels used the [same provider](../docs/architecture/spark-playground.md). The left trigger and close used Spark Button directly. The nested and right triggers used Nordkit Button. The panels log newest first; the sequence below is chronological.

| Action | Observed result |
| --- | --- |
| Open with Spark | Pass: trigger click → `onOpenChange · isOpen=true` → open transition ended. Dialog and backdrop visible. |
| Open nested dialog twice | Fail: two `Nested: trigger click` entries; no nested open change or second dialog visible. |
| Close the Spark dialog | Pass: close click → `onOpenChange · isOpen=false` → close transition ended. Backdrop and dialog gone. |
| Open with Nordkit five times | Fail: five `Nordkit: trigger click` entries, no open change or visible dialog. |

The logs show the displayed `isOpen` field, not a complete payload dump. They do not establish the cause, Nordkit close behavior, general nested overlay support, keyboard or focus behavior, scroll locking, cleanup or portal theme inheritance.

## Captures (filename times)

![22:22:42 — Spark dialog and backdrop after open](https://imagedelivery.net/ZIty0Vhmkm0nD-fBKJrTZQ/05063a7a-08b4-4726-47b5-0648cb885a00/public)

![22:22:59 — two nested clicks with only the original dialog visible](https://imagedelivery.net/ZIty0Vhmkm0nD-fBKJrTZQ/4c0481b2-f8f5-4f64-48eb-4be78ba25600/public)

![22:27:10 — direct Spark close sequence and five Nordkit clicks](https://imagedelivery.net/ZIty0Vhmkm0nD-fBKJrTZQ/9b806adf-87c6-4d09-d334-4026b2f59000/public)
