# 003 — Nothing process-wide lives on the heap

**Since:** 1.5.3.

A program may reset the allocator under the library: `alloc_reset()` rewinds the whole heap
and issues it again, and (stdlib 6.7.19) an `alloc_push(al)` scope sends `alloc()` to an
allocator the program later resets. A cmdit handle, and everything reached from it, dies
with the heap it was allocated on. That can be more than one: a table that grows, the argv
array and a verb's slice go on the heap that is current when they are needed, so a handle made
outside a scope and parsed inside it dies with the scope. That is the program's own choice.
What must not die is anything cmdit keeps *between* handles.

cmdit keeps three things for the process, and none is an `alloc()` pointer:

| State | Where it lives |
|---|---|
| The output buffer, `_cmdit_ob` | Static storage, 4096 bytes |
| The output session (`_cmdit_ob_n`, `_fd`, `_depth`) and `_cmdit_pint_ok` | Plain integers |
| `_cmdit_args_sum`, the checksum of the command line | A plain integer |

What follows from that:

- **Never cache an `alloc()` result in a global.** A lazily allocated buffer looks the same
  as a static one until a program resets the heap; then the library writes into memory the
  program owns. 1.4.0's output buffer and 1.3.2's argv array both did this until 1.5.3.
- **`cmdit_raw_argv` belongs to its handle.** Each handle allocates its own pointer array.
  The strings it points at are stdlib's, in one block that the handles share.
- **That block can be wiped too.** Before cyrius 6.7.19, `args_init` kept the command line on
  the heap. `_cmdit_args_load` therefore checks the block's checksum before each handle uses
  it, and reads the command line again if it changed. On 6.7.19 and later the block is a
  mapping of its own, which no reset can touch.
- **A program that writes into an argument string changes the checksum too,** on any pin. Its
  next handle has the original text, in a new block; where the command line cannot be read
  again, the parse is `CMDIT_ERR_ARGV`. The two cases cannot be told apart, and keeping a
  changed block would parse whatever a reset left there.
- **`getenv` has the same flaw on those older pins,** and there cmdit has no way to notice:
  stdlib caches the environment on the heap. After a reset a `cmdit_env` flag can read as
  unset, or take a value out of the program's own data. Build on 6.7.19 or later if you reset.
- **It is still process-wide.** Two threads inside cmdit at once share all three, even with a
  handle each: one thread's bad integer can be accepted on the other's say-so, and their
  output mixes. Call it from one thread at a time. A lock would bring the thread library into
  every consumer for a use none of them has.
- **A string value is not cmdit's.** `cmdit_get_str` returns a pointer into argv, or what
  `getenv` returned, which is a heap copy on Linux. After a reset it is as dead as the handle.
- **A static buffer costs nothing in the binary on cyrius 6.7.20 and later**, and its own size
  on an older pin. A bare top-level `var b[N]` is N *words*: `var b[4096]` is 32 KB.
