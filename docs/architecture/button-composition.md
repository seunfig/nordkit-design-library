# Button composition — contract addendum

[NOR-41](https://linear.app/nordkit/issue/NOR-41) selected Spark Button for actions. That decision assigns behavior ownership; it does not certify every context. In `start`, `nk-ui-button` uses Spark Button in action mode and an anchor for links. Link navigation is separate from dialog activation.

| Composition | Runtime evidence, 2027-01-01 |
| --- | --- |
| Nordkit action click | Forwarded in the playground |
| Nordkit as dialog trigger | Clicks logged without opening, standalone and nested |
| Nordkit as dialog close | Not demonstrated; the successful close used direct Spark |
| Other Spark contexts | No conclusion from this run |

[Evidence](../../verification/spark-provider-and-dialog.md) · [Investigation](https://linear.app/nordkit/issue/NOR-52) · [Verification policy](../governance/interaction-verification.md)

Preserve link semantics, variants, disabled and loading states. Do not add a second dialog controller to Button. The cause and final composition decision remain open.
