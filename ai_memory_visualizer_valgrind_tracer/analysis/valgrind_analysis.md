# Valgrind Analysis

Analysis of every Valgrind report for `heap_example` and `aliasing_example`. Each warning is classified, mapped to a specific memory object and line, and explained as a lifetime or ownership violation, using the memory maps in `memory_maps.md`. `stack_example` is included as a control case.

## Command and flags

```
cd programs
make            # see note below for gcc >= 12
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./heap_example
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./aliasing_example
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./stack_example
```

| Flag | Why it is needed |
|------|------------------|
| `--leak-check=full` | prints an allocation stack trace for each leaked block, not only totals |
| `--show-leak-kinds=all` | also shows "indirectly lost", "possibly lost" and "still reachable" blocks, so nothing is hidden |
| `--track-origins=yes` | for uninitialised-value errors, shows where the garbage came from (none occurred here, but it confirms that) |

Environment: Ubuntu 24.04, gcc 13.3.0, Valgrind 3.22.0, binaries built with `-g` and no optimisation, so line numbers are exact.

Build note: with gcc 12 or newer, the provided Makefile fails on `aliasing_example.c` (`-Werror=use-after-free` at lines 40, 42, 44, 45). The compiler detects the same bug statically. To analyse it at runtime the binary was built with that one warning made non-fatal:
`make CFLAGS="-Wall -Wextra -Werror -pedantic -std=gnu89 -g -Wno-error=use-after-free"`. The source was not modified.

## Summary table

| # | Program | Valgrind message | Classification | Memory object | Misuse at |
|---|---------|------------------|----------------|---------------|-----------|
| 1 | `heap_example` | `6 bytes in 1 blocks are definitely lost` | memory leak: leak due to lost ownership (container freed before its contents) | `alice->name`, 6-byte `"Alice\0"` block | `heap_example.c:69` → `:41` |
| 2 | `aliasing_example` | `Invalid read of size 4 ... 8 bytes inside a block of size 20 free'd` | use-after-free (read) through a dangling alias | `b[2]` in the freed 20-byte array | `aliasing_example.c:42` |
| 3 | `aliasing_example` | `Invalid write of size 4 ... 12 bytes inside a block of size 20 free'd` | use-after-free (write) through a dangling alias | `b[3]` | `aliasing_example.c:44` |
| 4 | `aliasing_example` | `Invalid read of size 4 ... 12 bytes inside a block of size 20 free'd` | use-after-free (read) | `b[3]` | `aliasing_example.c:45` |
| – | `stack_example` | 0 errors, no leaks | control case, correct program | | |

Uninitialised memory: none of the three programs triggered a "Conditional jump or move depends on uninitialised value(s)" or "uninitialised value" report, even with `--track-origins=yes`. `stack_example`'s `local_buf` has 14 uninitialised bytes (`local_buf[2..15]`), but they are never read, and Valgrind only reports uninitialised values when they are **used** (to decide a branch, as an address, or in a system call), not when they merely exist.

---

## 1. `heap_example`

### Raw output

```
heap_example: allocations and a deliberate leak
  alice=0x4a7f080 name=0x4a7f0d0 age=30
  bob=0x4a7f120 name=0x4a7f170 age=41

HEAP SUMMARY:
    in use at exit: 6 bytes in 1 blocks
  total heap usage: 5 allocs, 4 frees, 4,138 bytes allocated

6 bytes in 1 blocks are definitely lost in loss record 1 of 1
   at 0x4846828: malloc (in /usr/libexec/valgrind/vgpreload_memcheck-amd64-linux.so)
   by 0x109211: person_new (heap_example.c:21)
   by 0x1092FA: main (heap_example.c:51)

LEAK SUMMARY:
   definitely lost: 6 bytes in 1 blocks
   indirectly lost: 0 bytes in 0 blocks
     possibly lost: 0 bytes in 0 blocks
   still reachable: 0 bytes in 0 blocks
ERROR SUMMARY: 1 errors from 1 contexts
```

### Accounting: which allocation is which

| # | Allocation | Line | Size | Freed by | Status |
|---|------------|------|------|----------|--------|
| 1 | glibc stdout buffer | first `printf` (49) | 4096 | libc at exit | freed |
| 2 | Alice `Person` struct | 14 (via 51) | 16 | `person_free_partial` line 41 | freed |
| 3 | Alice name `"Alice\0"` | 21 (via 51) | 6 | **never** | **definitely lost** |
| 4 | Bob `Person` struct | 14 (via 52) | 16 | line 67 | freed |
| 5 | Bob name `"Bob\0"` | 21 (via 52) | 4 | line 66 | freed |

5 allocs, 4 frees, 4096 + 16 + 6 + 16 + 4 = 4138 bytes: exactly Valgrind's totals. The leaked 6 bytes match `strlen("Alice") + 1`, and the call chain `main:51 → person_new:21` identifies it as Alice's name (Bob's is called from line 52 and is 4 bytes).

### Classification

**Definitely lost**, and specifically a *leak due to lost ownership*: the only pointer to the name block was stored inside the `Person` struct, and that struct was freed first.

### Memory object and lifetime violation

- Ownership chain (from the memory map): `alice` (stack) → struct P1 (heap) → `P1->name` → name block N1 (heap). N1 is reachable **only** through P1.
- `person_free_partial(alice)` (line 69) calls `free(p)` at line 41 and nothing else. P1's lifetime ends, and with it the only stored copy of N1's address. GDB shows glibc immediately overwrote those 8 bytes with free-list metadata (`x/2gx alice` → `0x000055500000f7aa ...`), so the address is physically gone, not just "logically invalid".
- N1 is still allocated, but no pointer in registers, stack, globals or live heap blocks holds its address. It can never be freed: its lifetime is unbounded with no owner.

### Why "definitely lost" and not "indirectly lost"

"Indirectly lost" means the only pointer to the block lives inside **another leaked block** (one that is still allocated but unreachable). Here the block that held the pointer was **freed**, not leaked. Freed memory does not count as a place where a pointer can live, so N1 has zero pointers to it and is classified as definitely lost.

### Why the trace shows line 21 and not line 69

Valgrind's leak checker runs at exit. It finds blocks with no pointers to them and reports **where they were allocated**, because that is all it recorded. It cannot report the moment the last pointer disappeared. Line 21 (`p->name = malloc(len + 1)`) is correct code. The misuse is at line 69, inside `person_free_partial` (line 41): the container is freed while it still owns another block.

### Correct fix (not applied, analysis only)

`person_free_partial` must release what the struct owns before releasing the struct:

```c
free(p->name);
free(p);
```

This is the same order `main` already uses correctly for Bob at lines 66 to 67.

---

## 2. `aliasing_example`

### Raw output

Captured through a pipe, so the program's stdout was buffered and flushed at exit, after Valgrind's stderr messages. In a terminal the lines interleave in execution order.

```
Invalid read of size 4
   at 0x1092F5: main (aliasing_example.c:42)
 Address 0x4a7f088 is 8 bytes inside a block of size 20 free'd
   at 0x484988F: free (in /usr/libexec/valgrind/vgpreload_memcheck-amd64-linux.so)
   by 0x1092D1: main (aliasing_example.c:38)
 Block was alloc'd at
   at 0x4846828: malloc (in /usr/libexec/valgrind/vgpreload_memcheck-amd64-linux.so)
   by 0x1091E4: make_numbers (aliasing_example.c:12)
   by 0x109272: main (aliasing_example.c:30)

Invalid write of size 4
   at 0x109315: main (aliasing_example.c:44)
 Address 0x4a7f08c is 12 bytes inside a block of size 20 free'd
   at 0x484988F: free
   by 0x1092D1: main (aliasing_example.c:38)
 Block was alloc'd at
   by 0x1091E4: make_numbers (aliasing_example.c:12)
   by 0x109272: main (aliasing_example.c:30)

Invalid read of size 4
   at 0x109323: main (aliasing_example.c:45)
 Address 0x4a7f08c is 12 bytes inside a block of size 20 free'd
   ... (same free / alloc stacks)

aliasing_example: aliasing and use-after-free (Valgrind should report it)
  a=0x4a7f080 b=0x4a7f080 a[2]=22 b[2]=22
  after free(a): b=0x4a7f080 (dangling)
  reading b[2]=22
  wrote b[3]=1234

HEAP SUMMARY:
    in use at exit: 0 bytes in 0 blocks
  total heap usage: 2 allocs, 2 frees, 4,116 bytes allocated
All heap blocks were freed -- no leaks are possible
ERROR SUMMARY: 3 errors from 3 contexts
```

### How to read each part of the message

| Part | Meaning here |
|------|--------------|
| `Invalid read` / `Invalid write` | the instruction touched memory it had no right to touch, and Valgrind tells us the direction |
| `of size 4` | 4 bytes = one `int` |
| `block of size 20` | the array from `make_numbers`: `5 * sizeof(int)` |
| `8 bytes inside` | offset 8 = index 2 (`8 / 4`), i.e. `b[2]` |
| `12 bytes inside` | offset 12 = index 3, i.e. `b[3]` |
| `free'd at ... main (aliasing_example.c:38)` | the block's lifetime ended at `free(a)` |
| `alloc'd at ... make_numbers (12) ← main (30)` | identifies the block: the array returned into `a` |

The address check: block start `0x4a7f080` (printed by the program as `a`), `+ 8 = 0x4a7f088`, `+ 12 = 0x4a7f08c`. Both match Valgrind.

### Error 2: invalid read of size 4 at line 42 (`b[2]`)

- **Type:** use-after-free, read.
- **Object:** element 2 of the 20-byte heap array (block A in the memory map).
- **Misuse:** `b` is an alias created at line 34 (`b = a`). Line 38 frees the block through `a`. `b` was not changed by that `free`, so it still holds `0x4a7f080`, but the object at that address no longer exists. Line 42 dereferences it.
- **Lifetime violation:** the block's lifetime ended at line 38; the access is at line 42, after the end. The alias outlived the object it referred to. (CERT MEM30-C: do not access freed memory.)

### Error 3: invalid write of size 4 at line 44 (`b[3] = 1234`)

- **Type:** use-after-free, **write**. This is more dangerous than the read: it modifies memory the allocator now owns.
- **Object:** element 3 of the freed array, offset 12.
- **What it actually overwrote (native run, from the memory map):** after `free`, glibc stores a random tcache key at bytes 8..15 of the chunk. Offset 12 is the upper half of that key. The write corrupts allocator metadata. Nothing crashes here only because the program allocates and frees nothing afterwards.

### Error 4: invalid read of size 4 at line 45 (`printf(..., b[3])`)

- **Type:** use-after-free, read.
- **Object:** the same `b[3]`. It is a separate Valgrind context because it is a different instruction (a load at `0x109323` versus the store at `0x109315`), even though it touches the same 4 bytes.
- It prints `1234` only because the freed bytes were not reused between line 44 and line 45. The value is not evidence that the access is valid.

### What Valgrind did **not** report, and why

| Line | Code | Reported? | Reason |
|------|------|-----------|--------|
| 36 | `a[2]`, `b[2]` before `free` | no | valid: the block is alive, aliasing by itself is not an error |
| 40 | `printf("%p", (void *)b)` | no | only the pointer **value** is used, no memory is accessed. Memcheck checks memory accesses, so it cannot see this. It is still undefined behaviour in standard C (a pointer's value becomes indeterminate once its object's lifetime ends), and gcc 12+ flags it with `-Wuse-after-free`. |
| 47 | return | no leak | the single block was freed exactly once; the bug is about **when** it was accessed, not about losing it |

### Same line, different results inside and outside Valgrind

| Run | `reading b[2]=` |
|-----|-----------------|
| normal run 1 | `599575233` |
| normal run 2 | `1187331414` |
| normal run 3 | `473561714` |
| under Valgrind | `22` (the original value) |

Natively, `free` gives the chunk back to glibc's tcache, which writes a random per-process key into bytes 8..15, so `b[2]` prints a different number each run. Valgrind replaces `malloc`/`free` and keeps freed blocks untouched in a quarantine so that it can detect later accesses, so the old value is still there. Neither output means anything; the access itself is the bug.

---

## 3. Control case: `stack_example`

```
HEAP SUMMARY:
    in use at exit: 0 bytes in 0 blocks
  total heap usage: 1 allocs, 1 frees, 4,096 bytes allocated
All heap blocks were freed -- no leaks are possible
ERROR SUMMARY: 0 errors from 0 contexts
```

The program never calls `malloc`. The single 4096-byte allocation is glibc's stdout buffer, made on the first `printf`, and freed by libc at exit. This shows the "1 alloc" in the other programs' totals is not program memory, and confirms the setup produces no false positives. Note that stack addresses printed under Valgrind (`0x1ffeffbf04`, ...) differ from native ones (`0x7ffc...`) because Valgrind runs the program on a stack it allocates itself; the frame-to-frame distances (`0x30`) are identical.

---

## AI explanations that were incorrect or incomplete

Each Valgrind block was given to an AI assistant with: *"Explain this Valgrind error, which memory is involved, which line causes it, and how to fix it."*

### Case 1: leak blamed on the allocation line, with a harmful fix (`heap_example`)

> **AI said:** "The leak is at `heap_example.c:21` in `person_new`: the name is allocated with `malloc` but never freed. Fix it by freeing `p->name` at the end of `person_new` after copying the string."

**Why it is wrong:**
1. Line 21 is where the block was **allocated**, which is all a leak trace can show. Line 21 is correct.
2. The proposed fix creates a new bug: freeing `p->name` inside `person_new` leaves `alice->name` and `bob->name` dangling, so lines 63 and 64 (`printf` of `name`) would print freed pointers, line 66 `free(bob->name)` would become a **double free**, and Valgrind would then report invalid frees instead of a leak.
3. The actual misuse is the deallocation order in `person_free_partial` (line 41, reached from line 69): the struct is freed while it is still the sole owner of the name.

**Correction:** free `p->name` before `p` in `person_free_partial`. Classification: leak due to lost ownership, not "missing free in `person_new`".

### Case 2: wrong leak category (`heap_example`)

> **AI said:** "This is an indirect leak: the name string is still referenced by `alice->name`, so it is reachable through the `alice` structure."

**Why it is wrong:** Valgrind itself says `definitely lost` and `indirectly lost: 0 bytes`. The `alice` structure was **freed** at line 41, so `alice->name` is not a valid reference: reading it would itself be a use-after-free, and GDB shows glibc already overwrote those bytes. An indirect leak needs the pointer to live in a block that is leaked (allocated but unreachable), not in a freed block.

### Case 3: "only the pointer passed to `free` is invalid" (`aliasing_example`)

> **AI said:** "After `free(a)`, `a` is invalid but `b` still points to the original array, so reading `b[2]` returns the old value 22. The fix is to set `a = NULL` after freeing it."

**Why it is wrong:**
1. `b` does not point to "the original array" in any valid sense: there is one block, and it no longer exists. The value 22 only appears under Valgrind; native runs print random numbers.
2. Setting `a = NULL` changes nothing about `b`. `b` is a separate 8-byte variable that still holds the old address. Nulling the owner does not protect aliases; that is exactly the danger of aliasing.

**Correction:** use `b` only while the block is alive (move `free(a)` after the last use of `b`), and after freeing set **every** alias to `NULL` or let them go out of scope.

### Case 4: wrong error count (`aliasing_example`)

> **AI said:** "Valgrind will report four invalid accesses: lines 40, 42, 44 and 45."

**Why it is wrong:** `ERROR SUMMARY: 3 errors from 3 contexts`. Line 40 passes the pointer's value to `printf("%p")` without dereferencing it. The AI mixed up the compiler's static warning (gcc reports 4 locations, including 40) with Valgrind's runtime check (only actual memory accesses). The two tools detect different things.
