# Using tuquw

This usage guide shows how to run tuquw on INI and config files, from a one-off include map check to a step in a CI job.

```sh
python -m tuquw sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N settings |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
