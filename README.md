<!--no-pdf-->
# CMSC 131 Lab 2 Starter

[![lab2-checks](https://github.com/WhiteLicorice/cmsc-131-lab2-starter/actions/workflows/test.yml/badge.svg)](https://github.com/WhiteLicorice/cmsc-131-lab2-starter/actions/workflows/test.yml)

A C-callable library of sort, search, and utility routines in assembly. The manual is the assignment. This file is the repository's own notes.

## Layout

```text
Makefile       platform preamble and build rules
bench.c        provided: file I/O, timing, the C-side comparison, the hostile caller
cdecl.h        provided: the calling-convention macros
LICENSE        provided
sort.asm       yours
search.asm     yours
util.asm       yours
run_tests.sh   provided: the correctness gate
tests/         provided: the test corpus
```

## What to Run

On Windows, run these commands in Git Bash, the shell from Block 1. In that
shell, `make` is your alias for `mingw32-make`. On Linux, use your terminal.

```bash
make
make check
```

`make` builds `bench`. `make check` builds, then runs `./run_tests.sh`,
which reports each check and exits nonzero when any of them fail. Each run
is captured first. Its exit status is read before its text is examined,
so a program that prints the right line and then crashes still fails.

## Reading a First Run

The assembly files ship as stubs that assemble and link as-is, so the build
works before you write any code. Right now they do nothing useful, and 19
of the 36 checks fail. The seventeen that pass prove little. Four are files
that arrive empty, single-element, or already sorted. `gcd(0, 0)` expects 0.
The hostile caller cannot be upset by a stub that touches no register. The
rest are argument and file refusals that the harness performs before any
assembly runs. That red run is the correct starting state for a starter. The
badge stays red until you implement the routines.

The provided files are fixtures. The grader compares your fork against the
starter. An edit to `bench.c`, `Makefile`, `run_tests.sh`, or a `tests/`
file appears as a diff in the open.

## Documentation

The three sections at the end of this file are yours. Complete Design Notes
and Subsystem Ownership before the Week 1 progress report. Complete Quirks
and Issues before the Week 3 progress report. Each section says what it
needs. Leave the rest of this file as it is.

---

## Design Notes

Complete this section before the Week 1 progress report and finish it by
Week 3. The syllabus asks for problem analysis, a solution architecture,
and an estimated timeline. The manual's Deliverables section lists what
this activity adds. Keep each part short. Update it when the plan changes.

### Problem analysis

The four routines `bench.c` expects and what each one returns. Which
registers you preserve and why.

#### Binary Search

`bsearch_asm(arr, n, key)` searches a sorted array of signed 32-bit
integers. It returns an index containing the key, or `-1` if the key
is absent. With duplicate values, any matching index is valid.

The public routine calls `bsearch_recursive` with `lo = 0` and
`hi = n - 1`. The helper returns `-1` when `lo > hi`, which also
handles an empty array before any element is accessed.

The midpoint is calculated as `lo + (hi - lo) / 2` to avoid the
overflow that could occur with `lo + hi`. Signed comparisons allow
negative values to be compared correctly. If the midpoint does not
match, the helper recursively searches either `lo..mid-1` or
`mid+1..hi`.

Each helper call receives four arguments. The caller removes these
with `add esp, 16` after the call. The result returns in `eax`.

#### Greatest common divisor

`gcd_asm(a, b)` returns the greatest common divisor of two nonnegative
integers using recursive Euclid's algorithm. When `b == 0`, it returns
`a`. Otherwise, it calls the helper again with `(b, a % b)`.

Before division, `cdq` sign-extends `eax` into `edx:eax`. After
`idiv`, the remainder in `edx` becomes the second recursive argument.

The public routine resets `gcd_depth` once. Each helper invocation
increments it. Since Euclid's algorithm follows one recursive chain,
this count equals the deepest level reached, with the first counted
as 1. For example, `gcd(1071, 462)` returns `21` at depth `4`.

Each helper call receives two arguments, removed with `add esp, 8`.
The zero cases return `gcd(0, b) = b`, `gcd(a, 0) = a`, and
`gcd(0, 0) = 0`.

Both implementations use `eax`, `ecx`, and `edx` as working registers.
They leave `ebx`, `esi`, and `edi` unchanged, and preserve `ebp`
through `enter` and `leave`.

#### Registers

All four routines are called from C, so they follow cdecl. The caller
pushes the arguments right to left, so the first argument is at
`[ebp+8]`, the second at `[ebp+12]`, and the third at `[ebp+16]`. The
caller removes them after the call returns. The result goes in `eax`.

C expects `ebx`, `esi`, `edi`, and `ebp` to hold the same values after
the call as before it. A routine that uses one of them pushes it after
the prologue and pops it, in reverse order, before `leave`. `ebp` is
handled by `enter` and `leave`. The routines can change `eax`, `ecx`,
and `edx` freely, because C saves those itself when it needs them.

`esp` must also be back where it started. Every push has a matching
pop, and after each call a routine makes, it removes the arguments it
pushed (`add esp, 8` for two arguments).

The stubs use `pusha` and `popa`. `bsearch_asm`, `gcd_asm`, and
`sum_range_asm` do not, because `popa` also restores `eax` and so
overwrites the return value. `qsort_asm` keeps them. That is safe
because `qsort_asm` returns nothing.

`bench --hostile` checks this. It puts a known value in `ebx`, `esi`,
and `edi`, calls each routine, and fails if any of them changed or if
`esp` moved.

### Solution architecture

A stack frame diagram for one recursive call of `qsort_asm`, showing where
the arguments, the return address, saved `ebp`, and the saved registers
sit. Why `sum_range_asm` is reentrant.

#### Quicksort stack frame

`qsort_asm(arr, n)` starts the sort with `qs_rec(arr, 0, n - 1)` when
`n >= 2`. Each `qs_rec(arr, lo, hi)` call uses the following frame after
it saves the registers. The stack grows toward lower addresses.

| Stack slot (high to low) | Contents |
|---|---|
| `[ebp+16]` | Upper index `hi` (inclusive) |
| `[ebp+12]` | Lower index `lo` (inclusive) |
| `[ebp+8]` | Array pointer `arr` |
| `[ebp+4]` | Return address pushed by `call` |
| `[ebp]` | Caller's saved `ebp` |
| `[ebp-4]` | Saved `ebx` |
| `[ebp-8]` | Saved `esi` |
| `[ebp-12]` | Saved `edi` (where `esp` points after the saves) |

For example, the first partition of `[4, 2, 5, 1, 3]` places the pivot
`3` at index `2`. The left call receives `lo = 0` and `hi = 1`. Its
saved `esi` holds the parent's pivot index, so the parent can use it again
to start the right call at `p + 1 = 3`. Each child restores its saved
registers before returning, and the parent removes the three arguments
with `add esp, 12`.

#### Why `sum_range_asm` is reentrant

`sum_range_asm` calls `bench_callback` once, and `bench.c` starts a
second `sum_range_asm(1, 100)` inside that callback. The first call has
not finished yet. Both calls must still return the right sum.

They do, because neither call stores anything in `.data` or `.bss`.
Each call keeps `lo` and `hi` in its own stack frame, at `[ebp+8]` and
`[ebp+12]`. Each partial sum is in `eax` and is added on the way back
up the recursion. The second call pushes new frames below the first
call's frames and removes them before it returns. The first call's
frames are not changed.

The recursion is in a second routine, `sum_range_recursive`. Only
`sum_range_asm` calls `bench_callback`, so the callback runs once per
call from C and not once per level. `bench --reentrancy` reports
500500 for the outer call, 5050 for the nested call, and 2 callbacks.

### Measurements

The ratio `bench` reports on `random1000.txt`, `sorted1000.txt`,
`reverse1000.txt`, `duplicates.txt`, and `identical.txt`. Your worst case
and its cause. One improvement and its estimated effect.

| File | Ratio |
|---|---|
| `random1000.txt` | 0.37x |
| `sorted1000.txt` | 13.66x |
| `reverse1000.txt` | 9.01x |
| `duplicates.txt` | 4.81x |
| `identical.txt` | 10.97x |

The ratio is our time divided by the time of C's `qsort`. Each value is
the median of five runs of `bench --sort` on Windows. Each run is itself
the mean of 200 sorts. The ratio changes from run to run, so treat
each value as approximate. `sorted1000.txt` varied the most, from
11.90x to 17.05x.

`random1000.txt` is the only file where we are faster than C. That is
mostly because C's `qsort` calls a comparison function through a
pointer for every comparison, and `qsort_asm` compares two registers
directly. It does not show that our quicksort is better.

**Worst case: `sorted1000.txt`.** The pivot is the last element. In a
sorted array that is the largest value in the range, so the partition
moves nothing and the pivot stays at the end. Every call splits its
range into `n - 1` elements and 0 elements instead of two halves. The
sort makes about n²/2 comparisons, about 500,000 for 1000 numbers,
instead of about n log₂ n, about 10,000. The recursion is also 1000
calls deep instead of about 10.

`reverse1000.txt` is slow for the same reason: after the first
partition, each pivot is again the smallest or largest value left.
`identical.txt` is slow because every value equals the pivot. `arr[j]
<= pivot` is true for each one, so the pivot again ends up at the end.
`duplicates.txt` has only five different values, so each block of
equal values is sorted the same slow way.

**Improvement: median-of-three pivot.** Before partitioning, compare
`arr[lo]`, `arr[mid]`, and `arr[hi]`, and swap the middle value into
`arr[hi]`. On sorted and reversed input the median is the middle
value, so each partition splits the range in half. We estimate that
this brings `sorted1000.txt` and `reverse1000.txt` near the
`random1000.txt` ratio, below 1x, because the comparisons drop from
about 500,000 to about 10,000. It does not help `identical.txt`. That
needs a three-way partition, which keeps the values equal to the pivot
out of both recursive calls. We did not implement either change.

### Timeline

One line per week. Name the subsystem each week finishes and the member
who owns it.

| Week | Goal | Owner |
|---|---|---|
| 1 | Setup: ownership, timeline, and a build that runs `bench` on a provided file | @RalphREE |
| 2 | Sorting (`qsort_asm`) and Searching (`bsearch_asm`, `gcd_asm`) pass their checks | @AdrianMoser1 (Sorting), @Yomaruichi (Searching) |
| 3 | Convention and measurement: `sum_range_asm` reentrant, `--hostile` passes, all 36 checks, measurements | @RalphREE |
| 4 | Defense | All three |

## Subsystem Ownership

Complete this section before the Week 1 progress report. The manual lists
the three subsystems. Each member owns one. In a group of four, two members
share one. The commit history must agree with this table.

| Subsystem | Owner |
|---|---|
| Sorting (`qsort_asm` and its partition) | @AdrianMoser1 |
| Searching (`bsearch_asm`, `gcd_asm`) | @Yomaruichi |
| Convention and measurement (`sum_range_asm`, the benchmarks) | @RalphREE |

`gcd_asm` lives in `util.asm` but belongs to Searching, so @Yomaruichi owns it.
`util.asm` is shared: @Yomaruichi edits only `gcd_asm` and `gcd_depth`, and @RalphREE
edits only `sum_range_asm`.

Reviews: @Yomaruichi reviews Sorting, @RalphREE reviews Searching, and @AdrianMoser1 reviews
Convention and measurement.

## Quirks and Issues

Complete this section before the Week 3 progress report. The syllabus asks
for documentation of quirks and issues with the complete implementation.
One entry per item. State what happens, what causes it, and what the group
did about it.

### Known issues

- No wrong results are known. With all four routines merged, `make
  check` passes all 44 checks, including `--reentrancy` and `--hostile`.
- `qsort_asm` is slow on sorted, reversed, and repeated input. It is
  correct on all of them. See Measurements for the cause and the
  proposed fix.

### Quirks

- `sum_range_asm(2147483647, 2147483647)` could recurse without end.
  With only the `lo > hi` base case, the routine computes `lo + 1`,
  which wraps to -2147483648, so `lo > hi` is never true. The routine
  now stops when `lo == hi` and returns `lo`, so it computes `lo + 1`
  only when `lo < hi`, where it cannot overflow.
- `sum_range_asm` recurses once per number in the range, so a very
  large range uses a lot of stack. Each level uses 16 bytes. The
  reentrancy check sums 1..1000, which is well within the stack.

### Tests added

- `search_duplicate_edges.txt`: contains `-8 -8 0 4 9 9`.
  Checks duplicates at both ends, present values, and missing keys
  below, above, and between existing values.

Two files in `tests/`. `run_tests.sh` runs `--sort` and `--search` on
every file there, so each file adds two checks.

- `tiny2rev.txt`: two elements in reverse order (`5`, `-3`). The sort
  must swap them. Moser's `tiny2.txt` is the ordered pair.
- `negatives.txt`: twelve negative numbers, unsorted, with `-7` three
  times and `-2147483647` near the low end. It checks duplicates and a
  range with no zero or positive value. All the values have the sign
  bit set, so an unsigned compare also orders them correctly.
  `extremes.txt` is the file that catches an unsigned jump.

`sum_range_asm` is not read from a file, so its edge cases were run
from a small C driver linked with `util.obj`. Each case also checks
that `bench_callback` ran exactly once.

| Call | Expected | Result |
|---|---|---|
| `sum_range_asm(1, 1000)` | 500500 | pass |
| `sum_range_asm(5, 4)` (empty range) | 0 | pass |
| `sum_range_asm(7, 7)` | 7 | pass |
| `sum_range_asm(-3, 3)` | 0 | pass |
| `sum_range_asm(-10, -1)` | -55 | pass |
| `sum_range_asm(0, 0)` | 0 | pass |
| `sum_range_asm(2147483647, 2147483647)` | 2147483647 | pass |
| `sum_range_asm(-2147483648, -2147483648)` | -2147483648 | pass |
| `sum_range_asm(2147483646, 2147483646)` | 2147483646 | pass |
