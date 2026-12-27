# 242. Valid Anagram — my notes

*Русская версия: [0242-valid-anagram.ru.md](0242-valid-anagram.ru.md)*

**Brief:** [docs/problems/0242-valid-anagram.md](../docs/problems/0242-valid-anagram.md) ·
**Solved:** Python (September 2026), PHP and TypeScript (December 2026)

## What I wrote

| | sorting | hash-map |
|---|---|---|
| Python | `sorted(s) == sorted(t)` | one dict: +1 for each char of `s`, −1 for `t`, then all zero |
| PHP | `mb_str_split`, `sort`, compare with `===` | `array_count_values(mb_str_split(...))` for each, compared with `==` |
| TypeScript | `[...s].sort().join("")`, compare strings | two `Map`s, compare `size`, then every entry |

Sorting is O(n log n) time and O(n) space in all three. Hash-map is O(n) time everywhere; its
space is O(k) in Python and TypeScript, which iterate the string directly, but O(n) in PHP,
where `mb_str_split` builds the whole character array first. What differed was everything
around the algorithm.

## `==` means three different things

This is where I lost the most time. The same line of code is right in one language and always
false in another:

| | Python | PHP | TypeScript |
|---|---|---|---|
| list / array `==` | content | content | **reference** |
| dict / `Map` `==` | content | content, key order ignored | **reference** |

- In PHP, `$a == $b` on arrays means "same key/value pairs", in any order. `===` also demands
  the same order and types. My two tallies are built in different orders (`"anagram"` counts
  `a` first, `"nagaram"` counts `n` first), so `==` is the correct operator there and `===`
  would fail. For the sorted arrays both work, because `sort()` re-indexes to 0..n−1.
- In TypeScript an array and a `Map` are objects, so `==` and `===` only ask "is this the same
  object?". `[...s].sort() === [...t].sort()` and `sMap == tMap` were **always false**. Fixes:
  `.join("")` the sorted arrays into strings, which compare by content; for the maps, compare
  `size` and then loop with `for (const [key, value] of sMap)`.

**A function that always returns `false` passed 14 of the 24 tests**, every case where the
expected answer is `false`. A half-green suite can mean "half right" or "constant". Look at
which half.

## Smaller traps

**`for...in` vs `for...of` (TypeScript).** `for (const char in [...s])` yields the indices
`"0"`, `"1"`, `"2"`, not characters. `for...of` yields values. Python's `for x in` is JS's
`for...of`, which makes `for...in` an easy trap coming from Python.

**A missing key, three ways:**

| Python | PHP | TypeScript |
|---|---|---|
| `d.get(c, 0) + 1` | `($a[$c] ?? 0) + 1` | `(m.get(c) ?? 0) + 1` |
| | without `??`: `Undefined array key` warning | without `??`: `undefined + 1` is `NaN` |

TypeScript's strict mode caught the `NaN` before any test ran:
`Object is possibly 'undefined'`. That error is the type system doing its job.

**JS `.sort()` with no comparator sorts as strings.** Fine for characters, which is why the
sorting approach works. The same default gives `[10, 9, 1].sort()` → `[1, 10, 9]`, which is
why contains-duplicate needed `(a, b) => a - b`.

## PHP: `str_split` passes the tests and is still wrong

My first PHP version used `str_split`, and it passed all 24 tests, including the non-ASCII case
`"héllo"` / `"olléh"`. It passes because both strings contain the same *bytes*, and sorting or
counting bytes still matches.

But bytes are not characters. These two strings are made of the same four bytes, grouped
differently:

```
"Ёё"  = d0 81 | d1 91
"Бс"  = d0 91 | d1 81
```

`str_split` sorts or counts `{d0, 81, d1, 91}` on both sides and calls them anagrams.
`mb_str_split` splits into characters and correctly says no. Python iterates characters
natively, and TypeScript does too with `for...of` or `[...s]`, so only PHP needs the
`mb_` version.

**For the platform:** the reference note says a `str_split` implementation "fails only on
non-ASCII input". For this problem the contract's non-ASCII case does not catch it. A case like
`{"s": "Ёё", "t": "Бс", "expected": false}` in `0242-valid-anagram.json` would.

## What I would do differently

- My first PHP hash-map was two hand-written `foreach` tallies. `array_count_values` is exactly
  that loop, built in — PHP's answer to Python's `Counter`. The one-liner keeps the same
  complexity (O(n) time; O(n) space, because `mb_str_split` builds an array of characters
  first). Don't confuse it with `count_chars`, which also counts but counts **bytes**, so it
  has the same `"Ёё"` / `"Бс"` problem as `str_split`.
- Python's single map (+1 for `s`, −1 for `t`, check all zero) avoids comparing two maps
  entirely, so the TypeScript equality problem never comes up. Worth trying first next time.
- An early `if lengths differ: return false` skips all the counting for a common negative case.
