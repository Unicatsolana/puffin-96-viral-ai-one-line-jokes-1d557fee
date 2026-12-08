# Test results — Viral AI One-Line Jokes

Local tests run with Python 3.13.18 (standalone Python 3.13) from the
entry directory, using relative output directories. Test output
directories were removed after the checks.

## Entry

```text
I set twelve alarms because I don't trust myself, and somehow all twelve of me hit snooze.
```

- Characters (excluding trailing newline): 90
- Bytes (excluding trailing newline): 90
- File bytes (including trailing newline): 91
- Single line, non-whitespace, within 1-280 characters: pass

## Determinism (two runs, two output directories)

Commands (relative paths):

```sh
OUTPUT_DIR=out1 python3.13 main.py
OUTPUT_DIR=out2 python3.13 main.py
```

- `out1/entry.txt` sha256:
  `eb8519451c9da99aa6262abedfe11171bdb9e53fa5675b663a3fb7abf4df56b8`
- `out2/entry.txt` sha256:
  `eb8519451c9da99aa6262abedfe11171bdb9e53fa5675b663a3fb7abf4df56b8`
- Byte-identical (`cmp`): pass

## Grader-style run

```sh
OUTPUT_DIR=out3 python3.13 -P -s main.py
```

- Exit status: 0
- `out3/entry.txt` sha256:
  `eb8519451c9da99aa6262abedfe11171bdb9e53fa5675b663a3fb7abf4df56b8`
- Byte-identical to the first run (`cmp`): pass

## Scans

- Secret scan over `main.py`, `CANDIDATES.md`, `README.md`, `LICENSE`,
  and `.makefun/owner.json` (key/token/private-key patterns): clean
- Banned-call scan over `main.py` (subprocess, socket, eval, exec,
  dynamic import, shell, network libraries): clean
- Absolute-path scan over the snapshot files (home/temp paths): clean;
  the only absolute path is the `/output` default in `main.py` and
  `README.md`
- `main.py` uses only the Python standard library (`os`)
