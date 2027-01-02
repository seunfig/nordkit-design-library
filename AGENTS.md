# Nordkit contribution rules

Inspect the live project, installed public dependencies and registry by responsibility. Reuse the highest compatible component. Configure, compose or specialize before extending or creating. Similar styling does not prove reuse. Record candidates, ownership, evidence and gaps in the [composition matrix](docs/governance/README.md). Obtain review before changing public contracts, adding dependencies or bypassing existing behavior.

For Nordcraft work follow the pinned workflow and confirmation steps in that guide. Do not treat repository files as permission to edit, install or release. Keep project inventory here, not in the shared skills repository.

## Fresh-project onboarding · release candidate

1. Ask the editor AI to [set up the entire grouped theme](skills/nordkit-foundations-install/SKILL.md). Preview first; approve only the exact sandbox diff. No manual token entry, legacy migration or component-specific subset.
2. [Audit the theme](skills/nordkit-foundations-audit/SKILL.md) read-only. Verify both modes, native editor grouping and a second preview with zero changes.
3. Only then install Spark Core separately. Copy the desired editable components and use the [transfer audit](skills/nordkit-transfer-audit/SKILL.md) to check bindings and behavior.

Provide a commit-pinned skill link to the consumer agent; automatic discovery is not assumed. The original 09C.2 preview and single-file format were proposals. The grouped RC is a sandbox experiment, not a production release.
