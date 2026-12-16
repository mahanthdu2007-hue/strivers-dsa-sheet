# Striver's A2Z DSA Sheet

C++ practice solutions and small programs worked through while following Striver's A2Z DSA sheet.

## Files

| File | What it does | Key idea |
| --- | --- | --- |
| [1a.cpp](1a.cpp) | Reads an integer and prints it back | Basic input/output |
| [1c.cpp](1c.cpp) | Prints a grade from marks (90+ A, 70+ B, 50+ C, 35+ D, else FAIL) | `if` / `else if` chains |
| [1d.cpp](1d.cpp) | Prints the weekday for a number 1-7, otherwise `Invalid` | Branching on ranges/values |
| [1e.cpp](1e.cpp) | Sums every integer from `low` to `high` inclusive | `for` loop |
| [1f.cpp](1f.cpp) | Sums 50 terms starting at `d` (starts at 10 if `d == 0`), stepping by 10 | `while` loop inside a class |
| [1g.cpp](1g.cpp) | Reverses a vector in place (hardcoded `{1, 2, 3, 4, 5}`) | Two pointers via pass by reference |

## Run it

Requires a C++ compiler such as `g++`.

```bash
g++ 1a.cpp -o 1a && ./1a
```

Swap in any other file; `1a`, `1c`, `1d`, `1e` and `1f` read from stdin, while `1g` uses a hardcoded vector.

## Status

Early progress: a handful of introductory files. The harder sheet topics are not covered yet.
