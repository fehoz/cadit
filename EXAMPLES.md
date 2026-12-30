# gitiv examples

Worked examples for gitiv: each one shows a small input with a keepalive count problem and the exact report it produces.

## Example 1

```
$ gitiv sample1.txt
gitiv: request 1: warn (keepalive count)
```

Exit status: 1.

## Example 2

```
$ gitiv sample2.txt
gitiv: request 2: fix (keepalive count)
```

Exit status: 1.

## Example 3

```
$ gitiv sample3.txt
gitiv: request 3: ok (keepalive count)
```

Exit status: 0.

