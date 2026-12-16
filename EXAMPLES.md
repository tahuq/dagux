# dagux examples

Worked examples for dagux: each one shows a small input with a bom detect problem and the exact report it produces.

## Example 1

```
$ dagux sample1.txt
dagux: element 1: ok (bom detect)
```

Exit status: 0.

## Example 2

```
$ dagux sample2.txt
dagux: element 2: ok (bom detect)
```

Exit status: 0.

## Example 3

```
$ dagux sample3.txt
dagux: element 3: warn (bom detect)
```

Exit status: 1.

