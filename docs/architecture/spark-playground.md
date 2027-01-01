# Spark provider and playground

Current Nordcraft Kit `start` pattern ([07A](https://linear.app/nordkit/issue/NOR-54)), not an installation guarantee or final trigger decision.

Mount `nk-provider` once around page content. It supplies one Spark provider to its slot. Controls and test panels do not mount their own application providers. Spark supplies supported interaction primitives; Nordkit supplies presentation and variants. The page owns its view and theme. The provider is not a router or application state store.

On `/playground`, `nk-playground` places the themed content inside the provider. `nk-foundation-preview` isolates visual specimens. `nk-preview-dialog` keeps separate logs for two `nk-spark-proof-layer` instances. Each layer reports activation separately from dialog state and transition events. These fixtures are internal test infrastructure, not public components. The page is unlinked, not access-controlled.

The page theme alone does not establish portal inheritance. See [observations](../../verification/spark-provider-and-dialog.md), [Button contract note](button-composition.md) and [overlay lifecycle scope](https://linear.app/nordkit/issue/NOR-53).
