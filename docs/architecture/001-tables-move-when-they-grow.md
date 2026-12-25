# 001 — The flag and verb tables move when they grow

**Since:** 1.4.0.

`cmdit_new` allocates room for 16 flags, and the first `cmdit_verb` room for 16 verb rows.
Each table doubles when it fills, up to its cap (64 flags, 128 verb rows). A growth
allocates a new table, copies the used part, and points the handle at the new one. The old table is left behind; the stdlib allocator never frees.

What follows from that:

- **Address entries and rows by index, never by a pointer kept across a registration.**
  `_cmdit_entry(h, i)` and `_cmdit_verb_row(h, i)` compute the address from the handle each
  time. A pointer taken before a `cmdit_bool` / `cmdit_verb` call can point into the old
  table afterwards. The old table still holds the old bytes, so the bug shows up as stale
  data, not as a crash.
- **The handle keeps exactly one entry pointer: `err_entry` (ctx +96).** `_cmdit_add` moves
  it with the table, so `cmdit_err_flag` still answers correctly when flags are registered
  after a failed parse. A new field that stores an entry or row pointer must be moved the
  same way, or store an index instead.
- **The unused part of a table is whatever the allocator returned, not zeros.** The stdlib
  heap hands out zeroed memory, but an `alloc_push` arena hands out used memory once it has
  been reset. So `_cmdit_add` writes an entry's first six fields and clears the rest of that
  entry, and `_cmdit_verb_add` does the same for a row (1.5.3; before, `cmdit_new` and each
  growth cleared the whole table). Both clear *to the end of the entry*, so a field added
  later starts at 0 without a line of its own. g127 builds and grows a handle in a dirtied
  arena, which is what shows a missing clear; on the plain heap no test can.
- **The caps did not change.** Registering past 64 flags or 128 verb rows still returns -1.
  The public `CMDIT_FLAGS_MAX` / `CMDIT_VERB_MAX` are informational, as they have been since
  1.3.2.
