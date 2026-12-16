# Project records

Keep working drafts separate from reviewed versions. Use relative links to evidence when exporting a snapshot.

| Record | Maintainer | When to store it |
| --- | --- | --- |
| Phase 1 plan and revision history | Test leader | When an approved change is made |
| Test design, procedures and data | Manual lead with case owners | After review |
| Manual Suite v1.0 | Manual lead | Once all 48 cases have independent reviews |
| Manual Suite v1.1 and change notes | Manual lead | Only if a change is needed after freezing |
| Execution log and issue links | Case owners | After each run |
| Summary and contribution table | Test leader with team input | At closeout |

For a pending dependency, record the item, owner, required input, next check and affected case IDs. A case awaiting a prerequisite before any attempt stays **Not Run**. A case stopped by a missing prerequisite during an attempt is **Blocked**. Record the reason and retry after recovery.

The proposed label definitions in [labels.csv](../.github/labels.csv) are a setup reference. Check them against the labels actually present in GitHub Issues.
