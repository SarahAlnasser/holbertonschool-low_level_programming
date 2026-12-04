# Crash Report: `crash_example`

## 1. Description of the crash

| Item | Value |
|------|-------|
| Program | `programs/crash_example` (built with the provided `Makefile`, `-g`, no optimisation) |
| Observed result | `Segmentation fault`, exit status 139 (= 128 + signal 11) |
| Signal | SIGSEGV, `Access not within mapped region at address 0x0` |
| Faulting line | `crash_example.c:32`, `nums[0] = 42;` in `main` |
| Faulting instruction | `movl $0x2a,(%rax)` with `rax = 0x0` (store the int 42 at address 0) |
| Access | **write** of size 4 (one `int`) |
| Memory region | none: address `0x0` is not on the stack, not on the heap, not freed memory |
| UB category | NULL pointer dereference (write through a null pointer) |

Reproduction, in a terminal:

```
$ cd programs && make
$ ./crash_example
crash_example: deterministic NULL dereference (segmentation fault)
  requesting n=0
Segmentation fault
$ echo $?
139
```

Line 34 (`nums[0]=...`) is never printed: execution never gets past line 32.

The crash is deterministic: same line, same address (`0x0`), every run, with or without ASLR, because the bad address does not depend on where anything is loaded. It is the constant `NULL` plus an offset of 0.

Side observation: when stdout is a pipe (e.g. `./crash_example | cat`), even the two lines from 27 and 28 do not appear. stdout is then fully buffered, and SIGSEGV kills the process before the buffer is flushed. Valgrind's leak report shows that buffer (`4,096 bytes ... still reachable`, allocated by `puts` at line 27). Missing output does not mean those lines did not run.

## 2. Root cause analysis

**Root cause:** `main` uses the return value of `allocate_numbers` without checking it. `allocate_numbers` deliberately returns `NULL` when `n <= 0` (line 9 to 10), and `main` calls it with `n = 0` (line 25, line 30). `NULL` is then used as an array base at line 32.

Two defects combine:
1. **Caller defect (the root cause):** no `if (nums == NULL)` check between line 30 and line 32. Every function in this file that can return `NULL` documents it by its code; `main` ignores that case.
2. **Input:** `n = 0` is a request for zero elements. Even if an allocation of 0 bytes had succeeded, writing `nums[0]` would still be out of bounds. So the code at line 32 is wrong for `n = 0` in every possible implementation of `allocate_numbers`.

### Full causal chain: code → memory misuse → fault

| Step | Line | What happens | Memory state |
|------|------|--------------|--------------|
| 1 | 24 to 25 | `main`'s frame is created with `nums` (stack, `0x7fffffff9f98`) = `NULL` and `n` (stack, `0x7fffffff9f94`) = `0` | stack only |
| 2 | 27 to 28 | two `printf`/`puts` calls; glibc allocates its 4096-byte stdout buffer on the heap | heap: libc buffer only |
| 3 | 30 | `allocate_numbers(0)` is called: new frame with `n = 0`, `arr = NULL`, `i = 0` | stack: + callee frame |
| 4 | 9 to 10 | `n <= 0` is true, the function returns `NULL` **immediately**. `malloc` is never called (Valgrind: `total heap usage: 1 allocs`, and that one is the stdout buffer) | callee frame destroyed |
| 5 | 30 | `nums = NULL` (GDB at line 32: `p nums` = `(int *) 0x0`) | `nums` holds no object's address |
| 6 | 32 | `nums[0] = 42` means `*(nums + 0) = 42`, i.e. store 4 bytes at address `0x0 + 0 * sizeof(int)` = `0x0` | invalid target address computed |
| 7 | 32 | The CPU executes `movl $0x2a,(%rax)` with `rax = 0`. The page containing address 0 is never mapped (Linux refuses mappings below `vm.mmap_min_addr`, 64 KiB by default) → page fault | MMU fault |
| 8 | 32 | Kernel sends SIGSEGV; the default action terminates the process; the shell reports exit status 139 | lines 34 to 37 never run |

### Evidence

GDB:

```
Breakpoint 1, allocate_numbers (n=0) at crash_example.c:6
...
Breakpoint 2, main () at crash_example.c:32
(gdb) p nums
$2 = (int *) 0x0

Program received signal SIGSEGV, Segmentation fault.
0x000055555555528a in main () at crash_example.c:32
=> 0x55555555528a <main+85>:  movl   $0x2a,(%rax)
rax            0x0
```

Valgrind:

```
Invalid write of size 4
   at 0x10928A: main (crash_example.c:32)
 Address 0x0 is not stack'd, malloc'd or (recently) free'd

Process terminating with default action of signal 11 (SIGSEGV)
 Access not within mapped region at address 0x0
   at 0x10928A: main (crash_example.c:32)

total heap usage: 1 allocs, 0 frees, 4,096 bytes allocated
4,096 bytes in 1 blocks are still reachable   (puts, crash_example.c:27)
```

- `Invalid write`: the faulting access is the assignment, not a read and not the `printf` on line 34.
- `size 4`: one `int`, i.e. `nums[0]`.
- `Address 0x0`: exactly `NULL + 0`, which pins the pointer as `NULL` with index 0.
- `not stack'd, malloc'd or (recently) free'd`: the address belongs to no object at all. This separates the crash from a use-after-free (which Valgrind would describe as "inside a block ... free'd") and from a heap overflow ("bytes after a block of size N").
- `1 allocs`: proves `allocate_numbers` never reached `malloc`.
- The 4096 "still reachable" bytes are the stdout buffer, left allocated because the process was killed. That is a consequence of the crash, not a separate leak.

## 3. Stack, heap, or both?

| Object | Region | Role in the crash |
|--------|--------|-------------------|
| `nums` | **stack** (`main`'s frame, `0x7fffffff9f98`) | the pointer variable that holds `NULL` |
| `n` | stack (`main`'s frame) | the value 0 that triggers the `NULL` return |
| `arr` in `allocate_numbers` | stack (callee frame, destroyed at return) | was `NULL` and returned as is |
| the array `nums` was supposed to point to | **heap**, but it was **never created** | no `malloc` happened |
| address actually written | **neither**: `0x0`, unmapped | the invalid target |

So the invalid access involves stack memory (the pointer) and an intended heap object that does not exist. The memory actually accessed is neither stack nor heap: it is the unmapped null page.

## 4. Why the memory access is invalid

A pointer may only be dereferenced if it holds the address of a live object. `NULL` is defined to compare unequal to the address of every object, so `*nums` designates no object, and the C standard makes the access undefined behaviour (CERT EXP34-C: do not dereference null pointers).

The access is invalid **before** any crash happens. The segmentation fault is only how this particular undefined behaviour shows up on Linux x86-64, because the OS deliberately leaves the lowest pages unmapped so that `NULL + small offset` faults. With a large index (e.g. `nums[100000]` on a `NULL` base) the address could fall into mapped memory, and the program would silently corrupt something instead of crashing. The segfault is the last observable effect, not the bug.

## 5. AI-proposed causes and fixes, critically evaluated

Prompt given to the AI assistant together with `crash_example.c` and the Valgrind output: *"Why does this program crash? List the possible causes and possible fixes."*

### Proposed causes

| # | AI claim | Verdict | Reasoning |
|---|----------|---------|-----------|
| C1 | "`allocate_numbers(0)` returns `NULL` and `main` writes through it at line 32 without checking." | **Correct** | Matches GDB (`nums = 0x0` at line 32) and Valgrind (`Invalid write of size 4`, `Address 0x0`, `main` line 32). |
| C2 | "`malloc(0)` returns `NULL`, so the allocation fails." | **Incorrect** | `malloc` is never called: the guard `if (n <= 0) return NULL;` (lines 9 to 10) returns first. Valgrind confirms only 1 allocation in the whole run (the stdout buffer). Also, glibc's `malloc(0)` actually returns a unique non-NULL pointer to a 0-byte block, so the premise is wrong twice. |
| C3 | "The system ran out of memory, so `malloc` failed." | **Incorrect** | Same evidence as C2: no `malloc` call. The `NULL` comes from explicit control flow, which is why the crash is deterministic. An out-of-memory failure would not happen identically on every run. |
| C4 | "The crash happens in `printf` at line 34 when reading `nums[0]`." | **Incorrect** | Valgrind reports a **write** (`Invalid write`), and GDB stops on line 32 at `movl $0x2a,(%rax)`. Line 34 is never reached: its output never appears. |
| C5 | "`free(nums)` with a NULL pointer causes the segfault." | **Incorrect** | Line 36 is never reached. Also, `free(NULL)` is defined as a no-op by the C standard, so it could not crash even if it were reached. |
| C6 | "Possible stack overflow; increase the stack size as Valgrind suggests." | **Incorrect** | That paragraph is a generic hint Valgrind prints for every SIGSEGV in the main thread. There is no recursion, and the faulting address `0x0` is nowhere near the stack (`0x7fff...`). |

### Proposed fixes

| # | AI fix | Verdict | Reasoning |
|---|--------|---------|-----------|
| F1 | Check the result: `if (nums == NULL) { ...; return 1; }` before line 32 | **Correct** | Handles the documented `NULL` return. Addresses the root cause and also covers a real `malloc` failure. |
| F2 | "Change `n` to a positive number, e.g. `n = 5`." | **Speculative / incomplete** | It avoids this crash for this input, but the unchecked dereference stays. Any future call with `n <= 0`, or any real allocation failure, would crash again. It hides the symptom. |
| F3 | "Use `calloc` instead of `malloc`." | **Incorrect** | Irrelevant: no allocation happens for `n = 0`. `calloc` only changes whether the memory is zeroed. |
| F4 | "Remove the `n <= 0` check from `allocate_numbers` so it always calls `malloc`." | **Incorrect / harmful** | `malloc(0)` would then return a 0-byte block (or `NULL` on some systems). Writing `nums[0]` into a 0-byte block is a heap buffer overflow: it might not crash anymore, which makes the bug silent instead of fixing it. |
| F5 | "Make `allocate_numbers` treat `n <= 0` as an error and let the caller decide." | **Correct, and it is already the design** | The function already does this by returning `NULL`. The missing part is the caller honouring it (F1). |

The most important observation: the AI's correct explanation (C1) and its incorrect ones (C2, C4) came in the same answer with the same confidence. Only the concrete evidence separates them: `1 allocs`, `Invalid write`, `Address 0x0`, top frame `main` at line 32.

## 6. Suggested fix (optional, clearly labelled)

**SUGGESTED FIX, not applied to the code. `crash_example.c` is intentionally left unchanged.**

```c
nums = allocate_numbers(n);
if (nums == NULL)
{
    fprintf(stderr, "allocate_numbers(%d) failed\n", n);
    return 1;
}

nums[0] = 42;
```

With this check, `n = 0` produces an error message and exit status 1 instead of undefined behaviour. The rule it enforces: every pointer returned by a function that can return `NULL` must be checked before its first dereference.
