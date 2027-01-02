# 09C.2 · Foundation distribution proposal

Status: design for review. No release payload, migration, installer execution or approval to write. [Source inventory](../audits/09b-09c1.md) · [Preview procedure](../../skills/nordkit-foundations-install/SKILL.md)

## Delivery boundary

Author in Nordkit DL. Compare a reviewed snapshot against the live source before each release. Publish a versioned JSON data bundle pinned to an immutable Git commit, separate from component copies and Spark. Prefer one full set per project. Use the Button subset for regression, not as an independent source of truth. The proposed consumer adapter translates the data into additive native theme edits via the Nordcraft editor agent after separate approval. Manual theme editing is the fallback for small supervised trials. [Themes](https://docs.nordcraft.com/styling/themes) documents variants; [packages](https://docs.nordcraft.com/packages/creating-and-launching) does not establish theme transfer. Neither native JSON import nor automatic sync is assumed. Do not inject global CSS as a substitute.

## Bundle contract v1 (proposed, not a Nordcraft file format)

One UTF-8 JSON object with these required fields:

- `schemaVersion`: integer 1. `release`: immutable semantic version. `source`: project, branch, capture timestamp and source revision or frozen snapshot ID. Pin the containing commit externally. Never use a moving branch as a release.
- `modes`: Light and Dark plus recorded source defaults as information, not consumer settings. Map both modes explicitly to distinct target variants. Never change OS preferences, names or defaults by inference. Inventory extra target variants and fallback effects before approval.
- `tokens`: sorted array keyed by unique exact CSS custom property name under the Nordkit prefix. Each entry carries syntax, inheritance, initial value, description if present, and per-mode authored CSS expressions. Distinguish absent overrides from explicit values. Preserve units, aliases, calculations, mixes and fallbacks; do not substitute computed colors. Reject unsupported fields rather than dropping them.
- `fonts`: family, provider/source identifier, style, weight range or faces and required uses. Include only reviewed dependencies; sans Inter and mono DM Mono are mapped. Verify actual available weights before reuse. Registration of Inter Tight alone is insufficient reason to distribute it. No embedded font binaries or credentials.
- `checks`: expected unique counts, per-mode dependency edges derived from expressions, direct Button roots and expected reachable sets. Recompute rather than trusting counts. Reject duplicate keys, invalid syntax, unknown schema, truncated input, cycles and missing dependencies. Distinguish direct, transitive and union counts. Current fixture: 345 declarations; 43 Button roots, 51 reachable in each mode, 56 combined. Reconcile intentional changes against source before updating the fixture.

## Non-writing comparison

Compare complete definitions by exact name, mapped mode and field. Ignore JSON key order only. Include font coverage, defaults, inherited effects, and consumers outside Nordkit. Missing evidence is unknown, not empty. Keep a local receipt for future authorized runs: release pin, mapping, per-item baseline, ownership, accepted exceptions, pre/post snapshots. Never publish consumer data.

| Prior receipt | Current vs proposed | Proposal |
|---|---|---|
| None | Absent | Add candidate only |
| Any | Identical | Reuse; never claim ownership of pre-existing data |
| None or unowned | Different | Conflict; preserve, show affected uses |
| Owned | Current equals prior, proposed differs | Review upstream update |
| Owned | Proposed equals prior, current differs | Preserve local customization or deletion |
| Owned | Both changed differently | Conflict; resolve explicitly |
| Any | Removed upstream | Retain and report; no automatic pruning |

A changed primitive can affect unchanged aliases. Propagate conflicts to dependent roots in each variant. Never auto-rename (references would need a separate migration). Reuse compatible broader font coverage without narrowing it. A legacy theme, incomplete inputs, ambiguous mapping, unresolved conflicts or stale snapshot blocks application.

## Future write gate and recovery

1. Obtain a disposable branch and verified restorable baseline. Legacy migration is a separate owner decision and test. Compare migration alone, including old variables, fonts, defaults, usages and representative pages. Stop and re-baseline before any install.
2. Review exact diff and impact. Require separate scoped approval tied to project, branch, snapshot, release and mapping. Re-read immediately before writing; invalidate on drift. Stage dependencies before aliases and preserve unrelated settings. Do not assume atomicity.
3. On failure stop, record partial changes, compare against baseline and request owner-directed recovery on the isolated branch. Never revert concurrent edits or publish. Rehearse restoration and compare with baseline before trusting it.
4. Validate and compare actual definitions, untouched consumer content, both mode graphs and rendered fonts. Check visual control vs touch target at 639/640px, theme scope, focus, overflow and reduced motion. Repeat preview must propose zero writes. Separately exercise a conflicting alias, edited primitive, local deletion, broader font range and upstream removal. Only then evaluate an executable skill.

## 09B paper walkthrough → 09C.3

Supplied DL TEST/start evidence: legacy, 43 missing direct definitions, Inter registered, DM Mono absent. **BLOCKED** for migration review and absent release payload. No proof of how many of the other 302 names collide. No proposed write count. Next collect read-only consumer baseline and available migration UI, not a token installation. A full bundle still requires extraction and independent verification.
