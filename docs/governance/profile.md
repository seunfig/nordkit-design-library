# Nordkit design-system profile · nordkit r1

[NOR-34](https://linear.app/nordkit/issue/NOR-34) · [Authoring project](https://editor.nordcraft.com/projects/b82c24dd/branches/start/components/Homepage) · [Instruction source](project-instructions.md)

Initial configuration record, no prior revision. Basis: owner decisions, live editor inspection, merged governance and [audit](../references/coss-audit/README.md). Git history records author and date. Not approval to implement or distribute components.

## Authorities

- Visual, token and motion reference: [coss ui web](https://github.com/cosscom/ui/tree/aede69db2617f2db280be19bc2628630eafe0517/apps/ui) at aede69db2617f2db280be19bc2628630eafe0517, registry/default/ui and the matching particle source. [License and notice evidence](../references/coss-ui.md); review third-party assets separately. No redistribution in this batch.
- Method: seunfig/nordcraft-skills at 06f6a59f63791318d24528e76d12019d5f5f0849, WORKFLOW.md and adapters/coss/SKILL.md (experimental). No secondary adapter, optional packs or example wrappers. Use the [governance matrix](README.md) and preserve approved local contracts over upstream naming.
- Behavior: semantic HTML and public Spark Core primitives. Reference: skills/spark-core-nordcraft/SKILL.md at the skills pin. Spark Core is installed; the owner confirms the current package. Its version component displays 1.4.4 vs reference 1.5.0. Accepted, not an upgrade task. See the [family map](../references/coss-audit/inventory.md) for candidate controls including Button, Select, Dialog and Tabs. Verify live event payloads per batch. No assumed Spark equivalent for editable comboboxes.

## Live baseline vs proposals

NORDKIT DESIGN LIBRARY, project b82c24dd, branch start. Dedicated authoring project, not Nordkit18. Homepage, Default theme and a standalone documentation component, nk-agent-guide. No local UI wrappers yet. Workspace owner not independently confirmed. Native authoring and clipboard transfer require separate agreements.

| Area | Recorded decision or outstanding choice |
| --- | --- |
| Theme and typography | Default is active; Inter Tight is registered. Inter and DM Mono are design references, not installed by this change. Confirm exact theme names, mode mapping, weights, delivery, fallback and font rights before foundations. |
| Tokens | Foundation → semantic aliases → component-specific exceptions. Exact prefix pending foundations review. |
| Components | Proposed nk- namespace; validate grouping first. Confirm attributes, events and slots per contract. |
| Icons, motion, breakpoints | No approved icon dependency or enhancements. Extract observed motion and responsive rules, test reduced motion and confirm viewport values before styling. |
| Verification | Separate reuse inspection, editor validation, live keyboard/pointer and accessibility tests, and responsive visual evidence. Set required verification level per agreement; none claimed here. |

## Handoff and acceptance

1. Linear records intent, acceptance and outstanding decisions. Link the GitHub profile and review, not a duplicate token store.
2. GitHub stores contracts, provenance, decisions and verification links. Nordcraft owns live behavior and implementation. Compare manually; no source transfer implied.
3. Cape connection verified: Nordkit Design Library - NEW (01MB91XF8BZBBPH0XZ7FFZZBB7), Page 1 (RWNK), no frames at inspection. Do not use the old project. Record future frame and state links in the review. Screenshots do not establish runtime parity.
4. Start a new chat and ask: “Read nk-agent-guide as project context. Discovery only: assess a project card with a labelled input and submit action. Show the source pins and responsibility matrix. Make no changes.” Verify the skills SHA, reuse evidence, behavior owners and gaps. Attach result to NOR-34. This tests explicit retrieval, not automatic loading.
5. [Nordcraft documents dash grouping](https://docs.nordcraft.com/components/create-a-component#create-from-scratch). Inspect the editor sidebar with two approved sibling names such as nk-test-card and nk-test-card-header. Record the actual nesting and any deviations before standardizing. Do not infer nesting from filenames. No test components created here.
