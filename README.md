# args-count

`args-count` is a lightweight command-line tool that counts the occurrences of
words passed as arguments. By default, it sorts results from the lowest
frequency to the highest.

## Installation

### Recommended: pipx

For a command-line application, [pipx](https://pipx.pypa.io/stable/installation/)
installs the package in an isolated environment and makes its command available
on your `PATH`:

```powershell
pipx ensurepath
pipx install args-count
```

If `pipx ensurepath` updates your `PATH`, open a new terminal before running
`args-count`.

### Install with pip

```powershell
python -m pip install --upgrade args-count
python -m args_count -i hello hi Hello
```

Using `python -m args_count` avoids relying on the installed command being on
your `PATH`. To run `args-count` (or `args_count`) directly after installing
with pip, Python's scripts directory must be on your `PATH`. On Windows, if
PowerShell says the command is not recognized, find that directory with:

```powershell
python -c "import sysconfig; print(sysconfig.get_path('scripts', 'nt_user'))"
```

Add the displayed directory to your user `PATH`, then open a new terminal.
Alternatively, keep using `python -m args_count`.

## Requirements

- Python 3.8 or later

## Usage

```text
args-count [OPTIONS] WORD [WORD ...]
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

If you installed with pip and the `args-count` command is not on your `PATH`,
replace `args-count` in the examples below with `python -m args_count`.

## Examples

### Count words (case-sensitive)

```text
args-count apple banana Apple cherry banana apple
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
args-count -i apple banana Apple cherry banana apple
```

Output:

```text
1 cherry
2 banana
3 apple
```

### Reverse the order and show the distinct-word count

```text
args-count -i -r --a apple banana Apple cherry banana apple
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

## Screenshot

<img width="2240" height="961" alt="args-count command-line screenshot" src="https://github.com/user-attachments/assets/931f72f7-eddb-4817-9e98-2990777044a2" />
