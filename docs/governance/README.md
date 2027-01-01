# Composition first

[Decision source](https://linear.app/nordkit/document/03-composition-first-governance-and-agent-rules-492579075892) · [Architecture](https://linear.app/nordkit/document/02-coss-foundations-and-component-architecture-5b431a81bdce) · [Visual reference](../references/coss-ui.md)

## Nordcraft bootstrap (NOR-34)

After approval, add the following rule to the authoring project's always-loaded instructions. Start a fresh session and confirm the rule is present and a discovery-only request produces a matrix before permitting implementation. Record project, branch and evidence. Neither GitHub nor this guide installs or enforces instructions.

> Inspect live components, public installed packages and the Nordkit registry by responsibility. Reuse, configure and compose before specializing, extending or creating. Record candidate contracts, behavior owners, evidence and gaps before building. Get approval for new public APIs, dependencies and exceptions. Read seunfig/nordkit-design-library docs/governance/README.md and seunfig/nordcraft-skills WORKFLOW.md at 14209ce495fa3af65b7ae7c66f27eac0ff3b1caf via GitHub. Load only relevant guidance. Confirm the batch before implementation; report missing access instead of guessing.

## Workflow pin and scope

Merge of this change adopts [the inspected router](https://github.com/seunfig/nordcraft-skills/blob/14209ce495fa3af65b7ae7c66f27eac0ff3b1caf/WORKFLOW.md) as methodology. Read all referenced skills at the same commit. Check for upstream differences between batches, never silently upgrade. Native editor rules govern implementation.

1. Check actual access to sources, installed packages, editor, validation, live state and interaction testing. Identify the approved design profile and revision. Record unavailable checks.
2. Read governance, design-source intake and source profile, then one approved adapter. The [pinned adapters](https://github.com/seunfig/nordcraft-skills/tree/14209ce495fa3af65b7ae7c66f27eac0ff3b1caf/adapters) lack coss. **Separate follow-up:** propose and review a coss adapter and profile mapping before adapter-dependent implementation. Do not silently use affectUI or import examples or pattern packs without opt-in.
3. Inspect candidates, then relevant composition and Spark references. The router's Spark 1.5.0 reference is not proof of installation. Resolve discrepancies before building.
4. Confirm project, branch, workflow, profile and skills revisions, component list, matrix, dependencies, files, tests, unknowns and distribution scope with the owner. Native authoring and clipboard transfer are distinct. No automatic switching, fixing after audit or distribution. Reconfirm material changes.
5. Load the matching authoring guidance and use the pinned verification guide. Compare live implementations with registry contracts manually and link discrepancies to review. Do not claim synchronization.

## Discovery and decision record

Search by user intent and behavior, not just names. Compare definitions, installed versions, public attributes, events, slots, supported styles, keyboard semantics, state, representative usages and scenarios. An empty search is not proof of absence. Prefer a compatible Nordkit wrapper over a direct Spark primitive. Native semantic layout needs no gratuitous wrapper.

Copy this table into the PR or linked issue. One row per responsibility. If access is missing, defer and name what would resolve it.

| Requirement | Candidates and versions inspected | Decision | Behavior owner | Reason or gap | Evidence link |
| --- | --- | --- | --- | --- | --- |
| … | … | … | … | … | … |

Try in order: **reuse** unchanged → **configure** public options → **compose** real instances → **specialize** with a thin domain wrapper → **extend** compatibly → **create** a missing abstraction → **exception** for reviewed low-level behavior. **Defer** unresolved work. Classify behavior separately as native, spark, spark-composite, custom or deferred. Identify who owns primitive interaction, app data and shared context.

Example review: a resource card should compose Card and action controls if compatible, owning only content and arrangement. Reject duplicated card styling and nested interactive targets. Inspect Field for settings forms, Dialog for confirmation and Combobox for selection. Navigation search needs separate semantics. Documentation should render real controls. These are expectations, not installed inventory.

## Naming and registry contract

Proposed editor names: `nk-{namespace}-{family}` with optional `-{part}`. Examples: `nk-ui-button`, `nk-ui-card-header`, `nk-particle-field-password`, `nk-block-auth-sign-in`. Keep fixtures under `nk-example` or `nk-test`. Validate hyphen grouping in NOR-34 before standardizing. Do not rename stable IDs on display, file or catalog moves.

For each confirmed entry under [registry](../../registry/), record a unique immutable ID, kind, responsibility, lifecycle status, exact editor name and location, contract revision, attributes/defaults, event payloads, slots, variants, styling surface, state and behavior ownership, accessibility obligations, dependencies by ID and package version, source pin, scenarios and verification links. Distinguish proposed from live. This is a review contract, not a deployed schema.

## Exceptions and review

Before creating, explain why existing options and extensions fail, who owns behavior and what dependencies are needed. For exceptions, record the affected ID, alternatives, risk, mitigation, owner, approver, review date or removal trigger and tests in a linked decision. Require explicit owner approval before implementation of public changes, dependencies or exceptions. Revisit on upgrade. Block release on failed checks unless explicitly accepted and documented.

- [ ] Architecture: compare the matrix to actual component instances, not matching tokens; no private internals or duplicate focus logic.
- [ ] Technical: validate contracts, references, installed dependencies and scenarios.
- [ ] Behavioral: exercise keyboard, pointer, focus, accessible names and state transitions.
- [ ] Visual: compare both themes, responsive layouts, contrast and reduced motion with the pinned source. Record intentional differences.

Link evidence for each check or mark it unverified. Screenshots cannot prove interaction. Registry or CI checks can flag missing IDs, cycles and missing evidence, but cannot prove live reuse or rule compliance.
