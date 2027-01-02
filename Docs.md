# Documentation
Here's the documentation of **args-count**

## Usage
```text
python -m args_count [-h] [-i] [ -- json] [-r] [ -- a] words [words ... ]
```

| Option | Description |
| --- | --- |
| `-i`, `--ignore-case` | Ignore letter case when counting words. |
| `-r`, `--reverse` | Sort from highest frequency to lowest. |
| `--json` | Print the counts as formatted JSON. |
| `--a` | Print the number of distinct words after the counts. |
| `-h`, `--help` | Show help and exit. |

Words are case-sensitive by default. Words with the same frequency remain in
the order they were first encountered.



## Examples

### Count words (case-sensitive)

```text
python -m args-count apple banana Apple cherry banana apple
```

Output:

```text
1 Apple
1 cherry
2 banana
3 apple
```

### Ignore case

```text
python -m  args-count -i apple banana Apple cherry banana apple
```

Output:

```text
1 cherry
2 banana
3 apple
```

### Reverse the order and show the distinct-word count

```text
python -m  args-count -i -r --a apple banana Apple cherry banana apple
```

Output:

```text
3 apple
2 banana
1 cherry
3
```

### Print JSON

```text
python -m  args-count -i --json apple banana Apple cherry banana apple
```

Output:

```json
{
  "cherry": 1,
  "banana": 2,
  "apple": 3
}
```


