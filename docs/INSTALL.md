# Installing and running LogLens

This document covers how to set up and run LogLens on a CSV log file. For an overview of the project itself, please see the [README](../README.md).

## Before you begin

Requirements: 
- Python 3.10 or newer. 
- A terminal.
- A CSV log file with column headers named exactly `timestamp`, `level`, and `message`.
- Does not require `pip install` or other third party dependencies.

## Setup

- Go to the [LogLens repository on GitHub](https://github.com/mariafahim466/CMPT371-Assignment3).
- Select `Code` -> `Download ZIP`. Then, extract the ZIP file on your computer into the folder you want to work in.
- Open a terminal in the repository root.
- To confirm it's running, execute this command and confirm that LogLens displays its valid command-line options:
```bash
python loglens.py --help
```

**Note**: On some computers, you may need to use `python3`, or `py` instead of `python`.

## Use the sample data 

Run LogLens on the sample file within the repository using: 
```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```
Expected output: 
```bash
Records matching ERROR: 2
```

Or, to count all records, omit the optional `--level`:
```bash
python loglens.py --file data/sample_logs.csv
```
Expected output:
```bash
Records matching ALL: 6
```

To run LogLens on your own file, replace `data/sample_logs.csv` in the above commands with the path to your CSV file. LogLens reads your file but does not change it. 

## Command line options
- You can optionally use `--level` with one of the following: `INFO`, `WARN`, or `ERROR` to count logs that match the option.
- You may also optionally use `--help` to display valid command-line options.
- Using `--file` is necessary, the path to the CSV log file must follow it. 

## Troubleshooting

If LogLens does not produce the expected output, here are some things to check: 
- The command is being run from the repository root.
- The path provided after `--file` is where your CSV file lives.
- Your CSV column headers are named exactly `timestamp`, `level`, and `message`.
- If using a `--level` value, must be one of `INFO`, `WARN`, or `ERROR` in uppercase.
- You are using Python 3.10 or newer. 

## Reporting a problem 
LogLens runs locally. It does not upload your data. When reporting a problem: 
- Explain what you were trying to do.
- Include the command, and the output.
- Share a sanitized, minimal example of data instead of the full original file.
- Please do not post/share private or sensitive log data publicly. 
