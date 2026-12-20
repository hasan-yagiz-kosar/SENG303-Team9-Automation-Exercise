# Manual API tests and account deletion

Hasan Yağız Koşar · 20 December 2026 · Europe/Istanbul

**10 of 10 cases executed. 9 passed and 1 failed.** Each row counts once. The [execution record](hasan-t9-results-20261220.json) lists the run IDs, environments, timestamps and files for each case.

| Case | Check | Result | HTTP | JSON responseCode | Observation |
| --- | --- | --- | --- | --- | --- |
| [TC-API-001](TC-API-001/) | List products | Pass | 200 | 200 | All 34 products had an ID and a name. |
| [TC-API-002](TC-API-002/) | Unsupported POST | Pass | 200 | 405 | The second capture shows the request with no body. |
| [TC-API-003](TC-API-003/) | List brands | Pass | 200 | 200 | All 34 entries had an ID and a brand name. |
| [TC-API-004](TC-API-004/) | Search for `top` | **Fail** | 200 | 200 | Both runs returned 14 products. TD-F3-01 specifies 12. See DEF-002. |
| [TC-API-005](TC-API-005/) | Missing search field | Pass | 200 | 400 | The message identified the missing field. |
| [TC-API-006](TC-API-006/) | Valid login | Pass | 200 | 200 | User exists! |
| [TC-API-007](TC-API-007/) | Missing email | Pass | 200 | 400 | The API reported a missing email or password. |
| [TC-API-008](TC-API-008/) | Unregistered user | Pass | 200 | 404 | User not found! The observation and response omit the credentials. |
| [TC-API-009](TC-API-009/) | Duplicate registration | Pass | 200 | 400 | Email already exists! All 16 profile fields matched before and after. |
| [TC-X4](TC-X4/) | Delete account and retry login | Pass | 200 | 200 | Chrome and Firefox each accepted login before deletion and rejected it afterwards. |

## Search discrepancy

The [initial response](TC-API-004/20261220T201434_a1_response.json) and [repeat response](TC-API-004/20261220T201920_a2_response.json) included all 12 expected names plus Little Girls Mr. Panda Shirt (18) and Colour Blocked Shirt – Sky Blue (24). Both belong to Tops & Shirts. The UI report for [DEF-002](https://github.com/hasan-yagiz-kosar/SENG303-Team9-Automation-Exercise/issues/2) lists the same two products.

For [TC-X5](TC-X5/), the UI and API agreed on all 14 names in both runs. Manual Suite v1.0 requires the same **12** names from TD-F3-01, each exactly once. TC-X5 therefore remains Fail under DEF-002. The team counts this defect once across all affected cases.

## Supporting checks outside the ten cases

- The [smoke checks](SMOKE-API/20261220T184436_a1_smoke.json) covered the home page, products API, login and cart.
- **TC-X1 passed on the [second lookup](TC-X1/20261220T235842_a2_api.png).** API 14 returned HTTP 200 and JSON responseCode 200. All 14 expected profile fields matched the corrected registration, including Company (`Team9 QA`). Seva confirmed she had omitted Company during the [first attempt](TC-X1/20261220T183201_a1_api.png). The [comparison](TC-X1/20261220T235842_a2_comparison.json) retains the initial Fail as a voided input error. Seva owns the single counted result.

Hasan confirmed cleanup of his test accounts. The two TC-X4 runs each include the deletion response and the subsequent login attempt.
