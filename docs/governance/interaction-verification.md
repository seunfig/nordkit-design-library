# Verifying interactive composition

A component rendering correctly or emitting a click does not establish compatibility with its parent primitive. Require evidence in the intended composition before claiming support.

1. Compare the direct primitive and the composed control under the same provider. Record the environment, mode, component roles and activation method.
2. Separate activation from the resulting state, accessible relationships and visible outcome. Check each claimed role independently: a trigger pass does not verify a close control.
3. For overlays, record keyboard access, focus return, dismissal, nesting, scrolling, cleanup and portal themes where applicable. Distinguish failures from untested or unsupported behavior.
4. Keep dated observations in `verification/` and hypotheses and outstanding checks in Linear. Do not generalize a Dialog result to Select, Tooltip, Popover or other contexts.

Example: [Button composition](../architecture/button-composition.md) and its [dialog evidence](../../verification/spark-provider-and-dialog.md).
