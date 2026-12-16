# Execution evidence

Use one folder per case ID and distinguish separate attempts, including confirmation runs. Record date, time, time zone, tester, tool version and deployment date in the execution log.

Suggested naming pattern: `<case-id>/<YYYYMMDDTHHMMSS>_<attempt>_<ui-or-api>.<ext>`.

For cross-validation, keep both observations under the same run ID. For API evidence, preserve HTTP status separately from the response body. Remove cookies, credentials, tokens and personal information before committing. Use the ignored `raw/` directory only as temporary local storage.

A setup check, prior observation or planned result is never a new execution result.
