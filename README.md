# args-count

A lightweight Python command-line utility that counts how often each word appears in the arguments passed to it and prints the results sorted from lowest to highest frequency.


## Try it

Install from PyPI:

```bash
python -m pip install --upgrade args-count
```

Then run either:

```bash
args-count -i hello hi Hello
args_count -i hello hi Hello
python -m args_count -i hello hi Hello
```

The hyphenated command is the recommended name. The underscored command and
`python -m args_count` are compatibility options.

## Requirements

- Python 3.8+ 

If a pip-installed console command is not found on Windows or macOS/Linux,
make sure the Python Scripts directory is on `PATH`, or use
`python -m args_count` instead.

## Usage

```bash
args-count [-h] [-i] [-r] [--json] [--a] words [words ...]
```

### Arguments & Flags

| Flag / Argument | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `words` | `str` (1 or more) | Yes | One or more words to count. |
| `-i`, `--ignore-case` | Flag (`store_true`) | No | Ignore letter case by converting words to lowercase before counting. |
| `-r`, `--reverse` | Flag (`store_true`) | No | Sort in descending order (highest to lowest count) instead of ascending. |
| `--json` | Flag (`store_true`) | No | Print the sorted word counts as formatted JSON. |
| `--a` | Flag (`store_true`) | No | Print the number of distinct words after the output. |
| `-h`, `--help` | Flag | No | Show help message and exit. |


## Examples

### 1. Case-sensitive counting (default)

```bash
args-count apple banana Apple cherry banana apple
```

Output:

```text
1 banana
1 cherry
1 Apple
3 apple
```

### 2. Case-insensitive counting with `-i`

```bash
args-count -i apple banana Apple cherry banana apple
```

Output:

```text
1 cherry
2 banana
3 apple
```

### Descending sort with -r and distinct count with --a

```
args-count -i -r --a apple banana Apple cherry banana apple
```

Output:
```
3 apple
2 banana
1 cherry
```

### JSON output with --json

```bash
args-count -i --json apple banana Apple cherry banana apple
```
Output: 
```json
{
  "cherry": 1,
  "banana": 2,
  "apple": 3
}
```

----

<img width="2240" height="961" alt="image" src="https://github.com/user-attachments/assets/931f72f7-eddb-4817-9e98-2990777044a2" />


