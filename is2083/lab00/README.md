# Lab 00 — Contribute to Open Source with GitHub

**Week 1 · Status: pull request open**

## What the lab asked for

Verify a GitHub account, install Git, then fork a public repository containing broken
Python code, create a branch, fix the code, and open a pull request back to the original.

The deliverable is a link to that pull request, plus proof that Git is installed and the
profile is set up. A merged pull request is extra credit.

## The contribution

| | |
|---|---|
| Upstream | [`paulutsa/Buggy`](https://github.com/paulutsa/Buggy) |
| Fork | [`sarreola07/Buggy_Fixed`](https://github.com/sarreola07/Buggy_Fixed) |
| Branch | `fix-python-bugs` |
| Pull request | [paulutsa/Buggy#8 — Fix simple Python errors](https://github.com/paulutsa/Buggy/pull/8) |
| File changed | `buggy_total.py` (+3 −3) |

## The three bugs

`buggy_total.py` had three defects, one per line changed:

```diff
 def calculate_total(price, quantity):
     total = price * quantity
-    return totla
+    return total

 price = 5
 quantity = 3

-if quantity = 3:
-    Print("The total is:", calculate_total(price, quantity))
+if quantity == 3:
+    print("The total is:", calculate_total(price, quantity))
```

1. **`totla` → `total`** — misspelled variable. Raises `NameError` at call time, not at
   import, so the function definition looks fine until you actually run it.
2. **`=` → `==`** — assignment where a comparison belongs. In Python 3 this is a
   `SyntaxError`; the file will not even parse.
3. **`Print` → `print`** — wrong case. Python identifiers are case-sensitive, so `Print`
   is an undefined name.

## Verification

```bash
python buggy_total.py
```

```
The total is: 15
```

`5 × 3 = 15`, and the guard `quantity == 3` is true, so the line prints. No errors.

## Why the fork-and-branch workflow

You cannot push a branch into a stranger's repository — you do not have write access.
The standard open-source path is: fork the project to your own account, push your branch
to *your* fork, then open a pull request from the fork back to the original. The
maintainer reviews and decides whether to merge. Working on a branch rather than `main`
keeps the fork's default branch clean and matching upstream.
