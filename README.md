# LogLens

LogLens is a command-line Python tool that counts records in CSV log files. Users can count all records or filter them by log level (`INFO`, `WARN`, or `ERROR`).

The tool is intended for undergraduate computing students and new technical interns who are familiar with basic CSV files and terminal commands.

LogLens reads log files locally without modifying them. It does not diagnose system failures or repair log entries.


## Requirements

Before using LogLens, make sure you have:

- **Python 3.10 or newer**
- A terminal or command-line interface
- A CSV log file with the required columns

LogLens uses only Python's standard library, so no additional packages or dependencies are needed.

To check your Python version, run:

```bash
python --version
```

On some computers, you may need to use `python3` or `py` instead of `python`.


## Features

LogLens provides the following functionality:

- **Count all records:** Get the total number of records in a CSV log file.
- **Filter by log level:** Count records matching `INFO`, `WARN`, or `ERROR`.
- **Local processing:** Read CSV files without uploading or modifying them.
- **No additional dependencies:** Run the program using Python's standard library.

For detailed instructions, see the [installation and usage guide](docs/INSTALL.md).


## Getting started

1. Open the LogLens repository on GitHub.
2. Select **Code > Download ZIP** and extract the downloaded files.
3. Open a terminal and navigate to the extracted repository folder containing `loglens.py`. This folder is the **repository root**.
4. Run LogLens from the repository root using the instructions in the next section.

You do not need to run `pip install` or install LogLens as a separate package.

For more detailed instructions, see the [installation and usage guide](docs/INSTALL.md).


## Using the program

Run LogLens from the repository root, where `loglens.py` is located.

### Count records by log level

To count records with the `ERROR` level in the sample CSV file, run:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

Replace `ERROR` with `INFO` or `WARN` to count records with a different log level.

### Count all records

To count all records without filtering by level, omit the optional `--level` argument:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

### View command-line options

To see the available command-line arguments, run:

```bash
python loglens.py --help
```

The `--file` argument is required, while `--level` is optional.

**Note:** LogLens only counts records. It does not diagnose system failures, repair log entries, or modify the original CSV file.


## Input format

LogLens requires a CSV file with the following column headers, spelled exactly as shown:

| Column | Description |
| --- | --- |
| `timestamp` | Time associated with the log record |
| `level` | Log level of the record |
| `message` | Message associated with the record |

The accepted log levels are `INFO`, `WARN`, and `ERROR`. These values must be uppercase.

A sample CSV file is provided at [`data/sample_logs.csv`](data/sample_logs.csv).

To analyze your own CSV file, use the required column headers and provide its path using the `--file` argument.


## Command-line reference

| Argument | Description | Required |
| --- | --- | --- |
| `--file` | Path to the input CSV file | Yes |
| `--level` | Filter records by `INFO`, `WARN`, or `ERROR` | No |
| `--help` | Display available command-line options | No |

To review the available options, run:

```bash
python loglens.py --help
```

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.
