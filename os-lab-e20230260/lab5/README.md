# Lab 5 – Threads, Workers and Signals

## 1. Objective

The objective of this lab is to understand POSIX threads, shared memory, thread completion, and mutual exclusion.

## 2. Personal Values

| Worker | ID | Steps | Result |
|---|---:|---:|---:|
| Worker A | 4 | 4 | 16 |
| Worker B | 8 | 2 | 16 |

Each worker adds its ID to its result once per step.

## 3. Implementation

I completed the two TODO sections in `two_workers.c`.

- Used `pthread_join()` to wait for both workers.
- Checked the return code of each join.
- Used `strerror(rc)` to display errors.
- Printed both results after both workers finished.

## 4. Test Results

### Normal Test

- Worker A result: 16
- Worker B result: 16
- Exit status: 0

Evidence: `evidence/normal.txt`

### Changed-Case Test

Worker A was changed to 0 steps and Worker B to 1 step. Both IDs remained unchanged.

- Worker A result: 0
- Worker B result: 8
- Exit status: 0

Evidence: `evidence/changed.txt`

## 5. Important Concepts

### Threads and Shared Memory

Threads in one process share the address space, including global variables and the heap. Each thread has its own stack, registers, and program counter.

### Thread Completion

`pthread_join()` makes the calling thread wait until a specific worker finishes. Main must join each worker before reading its result.

### Mutual Exclusion

Joining does not prevent two workers from updating shared data at the same time. A mutex is needed to control access to shared data.

The delay in the worker function is not a lock or synchronization mechanism.

## 6. Prediction and Debrief

My prediction was saved before running the two-worker program. I reviewed my prediction using `oslab debrief lab5`.

## 7. Core Check

Command: `oslab check lab5`

Result: 4/4 Core milestones passed.

- Program builds without warnings.
- Both workers finish before main reports.
- Every `pthread_join()` return code is checked.
- Changed-case test passes.

## 8. Conclusion

This lab helped me understand how to create and join POSIX threads, check return codes, and read worker results safely after completion. I also learned that completion and mutual exclusion are different problems.
