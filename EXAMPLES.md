# qajef examples

Worked examples for qajef: each one shows a small input with a zone diff problem and the exact report it produces.

## Example 1

```
$ qajef sample1.txt
qajef: record 1: warn (zone diff)
```

Exit status: 1.

## Example 2

```
$ qajef sample2.txt
qajef: record 2: ok (zone diff)
```

Exit status: 0.

## Example 3

```
$ qajef sample3.txt
qajef: record 3: fix (zone diff)
```

Exit status: 1.

