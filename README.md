# args-count

A lightweight Python command-line utility that counts how often each word appears in the arguments passed to it and prints the results sorted from lowest to highest frequency.


### Install with pip

```powershell
python -m pip install args-count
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

## See it

Available on [PyPi](https://pypi.org/project/args-count/)

View it on the gallery of [HackClub's TTY YSWS](https://tty.hackclub.com/gallery)

## Screenshot

<img width="2038" height="814" alt="image" src="https://github.com/user-attachments/assets/0864878c-ded9-42d7-8706-d535ebf80524" />

