# Memory Maps

Step-by-step memory maps for `stack_example.c` (mandatory), `aliasing_example.c` (mandatory) and `heap_example.c` (optional). Each map was first generated with an AI assistant, then checked line by line against the source code, GDB and Valgrind, and corrected. The AI errors found are documented at the end.

## Method

| Item | Value |
|------|-------|
| Build | `cd programs && make` (`-Wall -Wextra -Werror -pedantic -std=gnu89 -g`, no `-O`, so `-O0`) |
| Platform | Ubuntu 24.04 x86-64, gcc 13.3.0, Valgrind 3.22.0 |
| Normal run | `./stack_example`, `./heap_example`, `./aliasing_example` |
| Addresses | GDB with `set disable-randomization on`, so they are stable and reproducible |

With ASLR on (normal run) the absolute numbers change every run, but the distances between them do not. For example, in a normal run `&local_int` at depth 0 and `&marker` at depth 0 were `0x7ffc2ff1a954` and `0x7ffc2ff1a9a4`: 0x50 apart, the same as in GDB. Under Valgrind the stack lives at `0x1ffeff....` because Valgrind sets up its own stack for the program; the layout is again the same.

Note on the build: on gcc 12 and newer, `make` fails on `aliasing_example.c` because `-Wall` enables `-Wuse-after-free` and `-Werror` makes it fatal (4 errors, lines 40, 42, 44, 45). To build the program for analysis without changing the source, only that warning is downgraded: `make CFLAGS="-Wall -Wextra -Werror -pedantic -std=gnu89 -g -Wno-error=use-after-free"`. With gcc 11 or older (e.g. Ubuntu 22.04) the original `make` works unchanged.

Notation:

- **STACK**: automatic storage in a function's frame; it ends when the function returns.
- **HEAP**: storage from `malloc`; it ends only when `free` is called on that block.
- **Owner**: the pointer responsible for calling `free` on a block. **Alias**: any other pointer holding the same address.
- `CFA`: the address GDB calls "frame at", i.e. the top boundary of a frame. On x86-64 the stack grows toward **lower** addresses.

---

## 1. `stack_example.c` (no heap from the program)

### Who owns which variable

| Variable | Declared in | Region | Lifetime |
|----------|-------------|--------|----------|
| `depth`, `max_depth`, `marker` | `walk_stack` | stack | one copy per `walk_stack` call; ends when that call returns |
| `label`, `depth` | `dump_frame` (parameters) | stack | per `dump_frame` call |
| `local_int` | `dump_frame` | stack | per `dump_frame` call |
| `local_buf[16]` | `dump_frame` | stack | per `dump_frame` call |
| `p_local` | `dump_frame` | stack | per `dump_frame` call; always points to the `local_int` of the **same** call |
| `"enter"`, `"exit"` | string literals | read-only data (`0x555555556069`), not stack | whole program |

`walk_stack` has no `local_int`, `local_buf` or `p_local`. Those exist only inside `dump_frame`.

### Step 1: `main` calls `walk_stack(0, 3)` (line 35)

```
0x7fffffff9fb0  +-------------------------------+  main          (CFA 0x7fffffff9fb0)
                | return address into libc, rbp|
0x7fffffff9fa0  +-------------------------------+  walk_stack d=0 (CFA 0x7fffffff9fa0)
                | saved rip/rbp                 |
                | marker   @0x7fffffff9f84 = 0  |
                | depth = 0, max_depth = 3      |
0x7fffffff9f70  +-------------------------------+
```

`marker = depth * 10 = 0` is computed at line 21.

### Step 2: `walk_stack(0)` calls `dump_frame("enter", 0)` (line 22)

```
0x7fffffff9fa0  walk_stack d=0   marker @0x...9f84 = 0
0x7fffffff9f70  +-------------------------------+  dump_frame("enter",0)  (CFA 0x7fffffff9f70)
                | local_buf @0x...9f40..9f4f    |  [0]='A' [1]='\0' [2..15]=leftover bytes
                | p_local   @0x...9f38 = 0x...9f34
                | local_int @0x...9f34 = 100    |
                | label @0x...9f28, depth @0x...9f24 = 0
0x7fffffff9f20  +-------------------------------+  (rsp)
```

`dump_frame`'s frame is 0x50 (80) bytes: `0x...9f70` down to `0x...9f20`.

`p_local` and `&local_int` print the same value because `p_local` is an alias of a **stack** variable in its own frame. That is safe: both die at the same moment.

### Step 3: `dump_frame` returns, `walk_stack(0)` recurses (line 26)

```
0x7fffffff9fa0  walk_stack d=0   marker @0x...9f84 = 0
0x7fffffff9f70  walk_stack d=1   marker @0x...9f54 = 10      <- inside the memory dump_frame("enter",0) used
0x7fffffff9f40  ...
```

The frame of `dump_frame("enter", 0)` is gone. Its memory is reused by the next call, `walk_stack(1)`. `local_int = 100` is still physically in some byte of that region until overwritten, but no valid name refers to it anymore.

### Step 4: deepest point, inside `dump_frame("enter", 3)` (GDB backtrace)

```
CFA              frame                       objects (address = value)
0x7fffffff9fb0   main
0x7fffffff9fa0   walk_stack(depth=0)         marker 0x...9f84 = 0
0x7fffffff9f70   walk_stack(depth=1)         marker 0x...9f54 = 10
0x7fffffff9f40   walk_stack(depth=2)         marker 0x...9f24 = 20
0x7fffffff9f10   walk_stack(depth=3)         marker 0x...9ef4 = 30, depth 0x...9eec = 3
0x7fffffff9ee0   dump_frame("enter", 3)      local_int 0x...9ea4 = 103
                                             p_local   0x...9ea8 = 0x...9ea4
                                             local_buf 0x...9eb0 = 'D','\0', 14 garbage bytes
```

Observations checked against the program output:

- Each `walk_stack` frame is exactly `0x30` (48) bytes: `9fa0 -> 9f70 -> 9f40 -> 9f10`. The program's own output shows the same step: `&marker` = `...a9a4`, `...a974`, `...a944`, `...a914`.
- Addresses **decrease** as depth increases: the stack grows downward.
- At this moment 4 different `marker` variables and 4 different `depth` parameters are alive at the same time, one per frame. They share a name, not storage.
- `local_buf` is only partly initialised. GDB shows `{0x44 'D', 0x0, 0xff, 0xff, 0xff, 0x7f, 0x0, 0x0, 0x2b, 0x52, 0x55, ...}` (bytes 2 to 15 are fragments of old saved addresses from earlier calls). This is not a bug only because the program prints `local_buf[0]` and never reads bytes 2 to 15.

### Step 5: unwinding (`dump_frame("exit", d)` at line 28, then return)

`depth < max_depth` is false at depth 3, so the recursion stops. Each level then:

1. calls `dump_frame("exit", depth)`, a **new** call that gets a new frame,
2. prints its own `marker`, which is still intact because its frame was never destroyed during the deeper calls,
3. returns, destroying its frame.

Order of frame destruction: `walk_stack(3)`, `(2)`, `(1)`, `(0)`, the reverse of creation (LIFO).

The `exit` lines print the **same addresses** as the `enter` lines at the same depth (e.g. `local_int` at `...a8c4` for depth 3 both times). That is not the same object surviving: the `enter` call's frame was destroyed when it returned, and the `exit` call, made from the same `walk_stack` frame, gets placed at exactly the same stack position. `local_int = 100 + depth` is recomputed by the new call.

### Valgrind confirmation

`0 errors`, `1 allocs, 1 frees, 4,096 bytes allocated`. The one allocation is not from the program: it is glibc's stdout buffer, created on the first `printf`. `stack_example` uses no heap memory.

---

## 2. `aliasing_example.c`

### Step 1: `main` starts (line 22)

```
STACK main
  n  @0x7fffffff9f7c  int   = 5
  a  @0x7fffffff9f80  int * = NULL
  b  @0x7fffffff9f88  int * = NULL
HEAP  (nothing)
```

### Step 2: `make_numbers(5)` (lines 4 to 20)

```
STACK make_numbers frame (below main)
  n = 5, i (loop counter)
  arr @0x7fffffff9f58 = 0x55555555a2b0
HEAP
  block A @0x55555555a2b0, 20 bytes (5 * sizeof(int)):  [0][11][22][33][44]
          owner: make_numbers.arr
```

### Step 3: return to `main`: `a = make_numbers(n)` (line 30)

```
STACK make_numbers frame: GONE (arr and i no longer exist)
STACK main
  a = 0x55555555a2b0   owner of A
HEAP
  block A [0][11][22][33][44]   still alive
```

`arr` (a stack variable) died; block A (a heap object) did not. Ownership moved from `arr` to `a` by returning the address.

### Step 4: `b = a;` (line 34): aliasing created

```
STACK main
  a = 0x55555555a2b0 --+
  b = 0x55555555a2b0 --+--> HEAP block A [0][11][22][33][44]
```

GDB: `p a == b` gives `1`. Line 36 prints `a=0x...2b0 b=0x...2b0 a[2]=22 b[2]=22`.
`b = a` copies the **address**, not the array. There is still exactly one block, now reachable under two names. `a` and `b` are two separate stack variables (8 bytes each, at `...9f80` and `...9f88`).
Ownership: one block can only be freed once. `a` is treated as the owner; `b` is an alias with no right to use the block after the owner frees it.

### Step 5: `free(a);` (line 38): lifetime of A ends

```
STACK main
  a = 0x55555555a2b0   dangling
  b = 0x55555555a2b0   dangling      <- unchanged, nobody told b
HEAP
  block A: FREED. glibc puts it on its tcache free list and reuses the bytes:
     bytes 0..7  (a[0], a[1]) = encoded "next free chunk" pointer
     bytes 8..15 (a[2], a[3]) = random tcache key (anti double-free check)
     bytes 16..19 (a[4])      = 44, untouched
```

GDB right after the `free`: `x/5dw b` gives `1431655770  5  208142811  -21634711  44`. The first four ints are allocator metadata, not the program's numbers.

`free` changes the **heap object's** state. It does not change any pointer variable: `a` and `b` still hold the same address, now invalid. Freeing "through `a`" kills the block for `b` too, because there was only ever one block.

### Step 6: line 40, printing `b`

The pointer value is printed but nothing is dereferenced, so no memory is accessed and Valgrind reports nothing here. In standard C, though, the value of a pointer becomes indeterminate when its object's lifetime ends, which is why gcc 12+ flags this line too.

### Step 7: line 42, reading `b[2]`: use-after-free (read)

Reads bytes 8..11 of the freed block, the low half of glibc's tcache key. Normal runs printed `599575233`, `1187331414`, `473561714`: different each run because the key is random per process. Under Valgrind it printed `22`, because Valgrind does not hand the block back to glibc; it keeps it unchanged in a quarantine to detect exactly this access.

### Step 8: line 44 to 45, `b[3] = 1234` then reading it: use-after-free (write, then read)

Writes 4 bytes at offset 12, which overwrites the upper half of the allocator's tcache key in freed memory. It prints `1234` because nothing reused the chunk between the write and the read. The program exits 0, but heap metadata has been corrupted; in a larger program a later `malloc` or `free` could misbehave far from this line.

### Step 9: return

No leak: the single block was freed once. All errors are accesses to the right object after its lifetime ended.

---

## 3. `heap_example.c` (optional)

### Layout of `Person`

```
offset 0  char *name   (8 bytes)
offset 8  int   age    (4 bytes)
offset 12 padding      (4 bytes)
sizeof(Person) = 16   (GDB: p sizeof(Person) = 16, &((Person*)0)->age = 0x8)
```

### Step 1: `alice = person_new("Alice", 30)` (line 51)

```
STACK person_new frame: name -> "Alice" (read-only literal), len = 5, i, p
HEAP
  P1 @0x55555555a2b0, 16 bytes  {name = 0x55555555a2d0, age = 30}
  N1 @0x55555555a2d0,  6 bytes  "Alice\0"   (len 5 + 1)
After return:
STACK main  alice @0x7fffffff9f90 = 0x55555555a2b0
```

Ownership chain: `alice` owns P1, and P1's `name` field owns N1. N1 is reachable **only through P1**.

### Step 2: `bob = person_new("Bob", 41)` (line 52)

```
HEAP
  P2 @0x55555555a2f0, 16 bytes  {name = 0x55555555a310, age = 41}
  N2 @0x55555555a310,  4 bytes  "Bob\0"
STACK main  bob @0x7fffffff9f98 = 0x55555555a2f0
```

Two nested ownership chains on the heap, rooted in two stack pointers. Four blocks plus glibc's stdout buffer = 16+6+16+4+4096 = 4138 bytes, matching Valgrind's `5 allocs ... 4,138 bytes allocated`.

### Step 3: `free(bob->name); free(bob);` (lines 66 to 67)

Correct order: the inner block N2 is freed while P2 (which holds its address) is still valid; then P2 is freed. `bob` is left dangling but unused.

### Step 4: `person_free_partial(alice)` (line 69)

```
person_free_partial frame: p = copy of alice
free(p) frees P1 only.
HEAP
  P1  FREED. GDB afterwards: x/2gx alice = 0x000055500000f7aa 0x20688357a3a6374d
      -> bytes 0..7, where name used to be, now hold allocator metadata
  N1 @0x55555555a2d0 "Alice\0"   STILL ALLOCATED, no valid pointer to it anywhere
```

The only pointer to N1 was `P1->name`, stored inside P1. Freeing P1 destroyed it (glibc even overwrote it). N1 can never be freed: a **leak caused by freeing the container before its contents**.

### Step 5: return

At exit: 6 bytes in 1 block still allocated, with no pointer to it. Valgrind: `6 bytes in 1 blocks are definitely lost`.

---

## AI-generated memory maps: errors found and corrected

Prompt used: *"Generate a step-by-step memory map of this C program: stack frames and local variables, heap allocations, pointer values and aliases, and object lifetimes."* Each answer was treated as a hypothesis and checked against the code, GDB and Valgrind.

### Error 1 (`stack_example.c`): variables placed in the wrong function

> **AI said:** "Each recursive call to `walk_stack` creates a frame containing `marker`, `local_int`, `local_buf` and `p_local`, so at maximum depth there are four copies of each on the stack."

**Why it is wrong:** `local_int`, `local_buf` and `p_local` are declared in `dump_frame`, not `walk_stack`. A `dump_frame` frame exists only during one `dump_frame` call and is destroyed before `walk_stack` recurses (line 22 finishes before line 26 runs). GDB at maximum depth shows 4 `walk_stack` frames but only **one** `dump_frame` frame, so there is one `local_int`, not four.

**Correction:** at maximum depth: 4 × (`depth`, `max_depth`, `marker`) in `walk_stack` frames + 1 × (`label`, `depth`, `local_int`, `local_buf`, `p_local`) in a single `dump_frame` frame (Step 4).

### Error 2 (`stack_example.c`): "the exit call shows the same frame still alive"

> **AI said:** "The `[exit]` output shows the same addresses as `[enter]` because `dump_frame`'s frame stays on the stack until the recursion unwinds, and `local_int` keeps its value."

**Why it is wrong:** the `enter` call to `dump_frame` returned before the recursive call was made, so its frame was destroyed. Its memory was then reused: at depth 0, `dump_frame("enter")` occupied `0x...9f20..9f70`, and `walk_stack(1)` was later placed in that same region (`marker` of depth 1 at `0x...9f54`, inside the old `dump_frame` frame). The `exit` call is a new invocation; it lands on the same addresses only because it is called from the same `walk_stack` frame, so the stack pointer is in the same place. `local_int` is recomputed (`100 + depth`), not preserved.

**Correction:** same address ≠ same object. Lifetime is per call (Step 5).

### Error 3 (`aliasing_example.c`): "`b` points to a copy of the array"

> **AI said:** "After `b = a`, `b` refers to the same data as `a`. Since only `a` is passed to `free`, `b` still points to valid memory until the program ends."

**Why it is wrong:** `b = a` copies an 8-byte address, not 20 bytes of data (GDB: `a == b` is `1`, one block at `0x55555555a2b0`). Lifetime belongs to the heap block, not to the pointer variable that is passed to `free`. After line 38 both pointers are dangling. GDB proves the block's contents changed right after `free` (`x/5dw b` gives allocator metadata instead of `0 11 22 33`).

**Correction:** one block, two names. `free(a)` ends the lifetime of the block for every alias (Step 5).

### Error 4 (`heap_example.c`): wrong leak size

> **AI said:** "`person_free_partial` doesn't free Alice properly, so the whole Alice record leaks: 16 bytes for the struct plus 6 bytes for the name."

**Why it is wrong:** `person_free_partial` does call `free(p)`, so the 16-byte struct P1 is freed. Only the 6-byte name N1 leaks. Valgrind confirms: `in use at exit: 6 bytes in 1 blocks`, and the trace points to `person_new (heap_example.c:21)`, the `malloc` of the name, not line 14.

**Correction:** leak = N1 only (6 bytes). The struct was released; its contents were not (Step 4).
