# Button composition — contract addendum

[NOR-41](https://linear.app/nordkit/issue/NOR-41) assigns action behavior to Spark Button. In Nordcraft Kit `start`, `nk-ui-button` selects its element by destination, not visual variant:

- Omitted, null, empty or whitespace-only `href`: render Spark Button. Use this mode for dialog triggers and close controls.
- Nonblank `href`: render a native anchor for navigation, not dialog activation. This check does not validate URLs.

Keep one provider. Spark handles dialog interaction; Nordkit supplies presentation and forwards clicks. Do not add a second dialog controller to Button.

| Composition | Light click evidence, 2027-01-01 |
| --- | --- |
| Nordkit action click | Forwarded even before the correction; not proof of activation |
| Nordkit as dialog trigger | Parent reached and nested open/close changes logged after correction |
| Nordkit as dialog close | Nested and parent close clicks followed by closed state and transition completion in D |
| Other Spark contexts | Not established by this run |

Preserve variants, disabled/loading behavior and link navigation. These require separate regression checks.

[Evidence](../../verification/spark-provider-and-dialog.md) · [Investigation](https://linear.app/nordkit/issue/NOR-52) · [Verification policy](../governance/interaction-verification.md)
