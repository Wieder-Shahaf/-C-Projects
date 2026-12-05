# C Programming Exercises

Three independent C exercises explore how data representation affects an algorithm. The set examples implement the same familiar operations over arrays and doubly linked lists.

| Source | What to inspect |
|---|---|
| [Array sets](Sets.c) | Union, intersection, and difference, including versions for sorted arrays that advance two indices. |
| [Linked-list sets](Struct%26Logic.c) | Construct sets, test membership, remove duplicates, and release allocated nodes. |
| [Change calculator](Change_Calculator.c) | Sort denominations, take them largest-first, and report any remainder. This greedy strategy can miss an exact solution for some coin systems. |

## Run a worked example

From the repository root, compile the linked-list exercise on its own:

```bash
cc -std=c11 'Struct&Logic.c' -o sets
./sets
```

The bundled driver prints sets for several examples, including an empty set. Clang also reports a missing return value in the `evaluate_grade` driver.
