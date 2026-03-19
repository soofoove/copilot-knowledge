---
description: 'Review a C# file or project for code quality, security, performance, and maintainability issues.'
agent: 'ask'
---

Review the selected code or file for:

1. **Correctness** — bugs, null handling, race conditions, resource leaks
2. **Security** — input validation, secrets exposure, injection risks
3. **Async** — sync-over-async, missing cancellation, fire-and-forget
4. **Performance** — unnecessary allocations, N+1 queries, missing streaming
5. **Maintainability** — naming, complexity, unnecessary abstractions, dead code

Prioritize findings by severity (bug > security > performance > style). For each finding, explain the risk and show the fix.
