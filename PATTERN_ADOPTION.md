# Pattern adoption: audiobook-conformance

Relationships to the pattern canon (pattern-standards), verified against code.
Format: pattern-standards/references/adoption-format.md. Thin two-file CLI,
so only the one direct claim is made.

| Pattern | Status | Evidence |
|---|---|---|
| T1 | adopted | src/lib.rs:615 (ffprobe JSON parsed into typed ProbeOutput once; src/lib.rs:581 shells out to the ffprobe binary) |
