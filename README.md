# LogLens - find all your log problems fast

LogLens is a local script that counts records by log level, and doesn't modify the file or diagnose problems. It is intended for undergraduate computing students and technical interns who understand basic CSV files and have used a terminal. It flags problems in your files, so you can use it to make decisions about your system. 

## Requirements
- Python 3.10 or newer. Does not require `pip install` or other third party dependencies.
- Expects CSV files with column headers named exactly `timestamp`, `level`, and `message`.

## Get started

LogLens does not need to be installed. To run it:

1. Clone this repository to your computer.
2. Open a terminal in the repository root.
3. Run one of the commands in the [Quick start] section below.

For step-by-step setup and troubleshooting, see the [installation guide](docs/INSTALL.md).

## Quick Start
From the repository root, run:
```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected result: 
```bash
Records matching ERROR: 2
```

You may also remove the optional level: 
```bash
python loglens.py --file data/sample_logs.csv
```

Expected result: 
```bash
Records matching ALL: 6
```

## Reporting a problem
LogLens runs locally. It does not upload your data. When reporting a problem, do not share private or sensitive data publicly. Instead, describe the problem and include a sanitized, minimal example. 
