# SENG303 · Team 9 · Automation Exercise

**Phase 2 · Manual testing and UI–API cross-validation**

Checkpoint 1 is due on 21 December 2026. Our target for completing the technical work is 20 December.

We check whether [Automation Exercise](https://automationexercise.com/) reports consistent outcomes across its web interface and API. Phase 1 defines a baseline of 48 cases, comprising 34 UI cases, 9 manual API cases and 5 cross-validation cases. Each case has one owner, even when two people perform its steps.

## Working agreement

1. Use the shared test sheet for cases, data and execution records. Use Git for versioned snapshots and reviewed evidence.
2. Agree on expected results before execution. For each API step, specify HTTP status and the JSON field `responseCode` separately. Record the expected message or data check and its source.
3. Have a teammate review each case they did not author. Record the reviewer and resolve findings before freezing a dated **Manual Suite v1.0**.
4. Run the smoke test first. Start the full run only after all entry criteria are met. Keep test results separate from frozen case definitions.
5. Link each run to its case and evidence. Re-run each failure once and record both attempts. Check for duplicates before using the [defect report template](.github/ISSUE_TEMPLATE/defect.md).
6. Preserve v1.0. Record any subsequent changes and their reasons in v1.1.

## Repository contents

| Location | Purpose |
| --- | --- |
| [Project records](docs/README.md) | Plan revisions, design, frozen suites and handoffs |
| [Postman](postman/README.md) | Shared environment and collection exports |
| [Evidence](evidence/README.md) | Redacted UI and API evidence linked to actual runs |
| [Issue labels](.github/labels.csv) | Proposed severity, feature and component labels |

Use invented data only. Keep credentials, cookies and unredacted exports out of Git. Do not enter payment details or place orders.

## Test references

- [Published API operations](https://automationexercise.com/api_list)
- [Published UI behavior](https://automationexercise.com/test_cases)
- Team 9 Phase 1 Test Plan v1.0, sections 3, 5–8 and 11–14
- SENG303 Phase 2 Student Instructions, steps 1–5
