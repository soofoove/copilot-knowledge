---
description: 'Analyze a .NET solution and produce a prioritized list of tech debt, modernization opportunities, and quick wins.'
agent: 'ask'
---

Scan this .NET solution and produce a prioritized tech debt report:

## Analysis Areas

1. **Compiler warnings** — List all warnings and their severity.
2. **Obsolete APIs** — Find deprecated/obsolete method calls and suggest replacements.
3. **Dead code** — Identify unused methods, fields, usings, and unreachable code.
4. **Nullable gaps** — Check if `<Nullable>enable</Nullable>` is set; list blanket `!` suppressions.
5. **Async issues** — Find sync-over-async (`.Result`, `.Wait()`), missing cancellation, async void.
6. **Modern C# opportunities** — List places where file-scoped namespaces, primary constructors, pattern matching, collection expressions, or raw strings would simplify code.
7. **Package health** — Check for outdated or vulnerable NuGet packages.

## Output Format

Group findings into: **Critical** (bugs, security) → **High** (obsolete APIs, async issues) → **Medium** (modernization) → **Low** (style, cosmetic).

For each finding, show the file, line, issue, and suggested fix.
