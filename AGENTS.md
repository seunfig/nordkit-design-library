# Nordkit contribution rules

Inspect the live project, installed public dependencies and registry by responsibility. Reuse the highest compatible component. Configure, compose or specialize before extending or creating. Similar styling does not prove reuse. Record candidates, ownership, evidence and gaps in the [composition matrix](docs/governance/README.md). Obtain review before changing public contracts, adding dependencies or bypassing existing behavior.

For Nordcraft work follow the pinned workflow and confirmation steps in that guide. Do not treat repository files as permission to edit, install or release. Keep project inventory here, not in the shared skills repository.

## Consumer audit skills

- [Transfer audit](skills/nordkit-transfer-audit/SKILL.md): compare pasted source and check Spark dependency reconnection after an owner intervention.
- [Foundations audit](skills/nordkit-foundations-audit/SKILL.md): trace theme aliases, check consumer collisions and verify rendered fonts.
- [Foundation installation preview](skills/nordkit-foundations-install/SKILL.md): experimental, read-only baseline and conflict report under the [09C.2 proposal](docs/architecture/09c2-foundations.md). Cannot apply or migrate.

All three are read-only. Provide the relevant skill and baseline to the consumer agent if it cannot access this repository. Example: “Use the Nordkit transfer audit for 09B on the existing Button. Compare against my 09A report. Report only; do not repair.”
