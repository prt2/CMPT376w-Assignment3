# Set up and run LogLens

This guide walks you through running LogLens on the included sample CSV, then on your own file. It assumes you know basic CSV formatting and have used a terminal. For an overview of what LogLens does, see the [LogLens README](../README.md).

## Check your Python version

LogLens requires Python 3.10 or newer and uses only the Python standard library. You do not need to run `pip install`.

Open a terminal and run:

```bash
python --version
```

If `python` is not available or reports an older version, try `python3 --version` or `py --version`. Use the launcher that reports Python 3.10 or newer in place of `python` in the commands below. If none does, install or update Python before continuing.

## Get the project files

1. On the LogLens GitHub repository page, select **Code → Download ZIP**.
2. Extract the ZIP file.
3. In your terminal, use `cd` to open the extracted folder that contains `loglens.py` and the `data` folder. This is the **repository root**. Run the commands below from this folder.

## Verify that LogLens runs

Count the `ERROR` records in the [sample CSV](../data/sample_logs.csv):

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

Omit `--level` to count all records:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

To see the available command-line options, run `python loglens.py --help`.

## Use your own CSV file

Make sure the first row contains these exact column names:

| Column | Contents |
| --- | --- |
| `timestamp` | Time associated with the log record |
| `level` | Log level: `INFO`, `WARN`, or `ERROR` |
| `message` | Text of the log entry |

Pass your file's path to `--file`. You do not need to move the CSV into the repository. For example, if your file is named `my logs.csv` inside a `logs` folder in the repository root, run:

```bash
python loglens.py --file "logs/my logs.csv" --level WARN
```

Replace `logs/my logs.csv` with your file's path and keep the quotes if the path contains spaces. To filter by level, use uppercase `INFO`, `WARN`, or `ERROR` with `--level`.

## Troubleshoot common problems

| If you see this | What to check |
| --- | --- |
| Your terminal cannot find Python | Repeat the [Python version check](#check-your-python-version) and use the same launcher in each command. |
| Python cannot open `loglens.py` | Run the command from the repository root, the folder containing `loglens.py`. |
| LogLens reports `File not found` | Check the spelling of the path passed to `--file`. Relative paths start from the repository root when you run the commands as shown. Quote paths that contain spaces. |
| LogLens reports `Cannot read file` | Check that you have permission to read the CSV. |
| LogLens reports missing CSV columns | Check the header row for the exact names `timestamp`, `level`, and `message`. |
| LogLens rejects an argument | Supply the CSV path after `--file`. If you use `--level`, check the spelling and capitalization of its value. |

## Report a problem without sharing private logs

LogLens reads CSV files locally. It does not upload or modify them.

If you open a public GitHub issue, describe the problem and include the command and error message with any sensitive details removed. If sample data is needed, share only a minimal, sanitized CSV that reproduces the problem. Do not attach your original log file.
