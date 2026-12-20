---
"@composio/cli": patch
---

`composio search --human` now caches primary tool definitions only for the results it shows. A missing definition for a tool hidden by `--limit` or `--toolkits` no longer prevents the selected tools from printing. JSON output is unchanged.
