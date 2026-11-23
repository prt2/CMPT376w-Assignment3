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



## Getting started

1. Open the LogLens repository on GitHub.
2. Select **Code > Download ZIP** and extract the downloaded files.
3. Open a terminal and navigate to the extracted repository folder containing `loglens.py`. This folder is the **repository root**.
4. Run LogLens from the repository root using the instructions in the next section.

You do not need to run `pip install` or install LogLens as a separate package.

For more detailed instructions, see the [installation and usage guide](docs/INSTALL.md).


## Using the program

Run the following command after you have found the correct folder:

`loglens --input mylog.csv --severity error`

The software scans your log, fixes mistakes, and shows you what went wrong. You will see a number once it is finished. You can also run it on real production files without worrying about any side effects.

## Input format

The input should be a CSV file. Log files tend to have fields describing the time and what happened, but LogLens is flexible and will work with whatever columns your monitoring system uses. A small example is included somewhere in this repository.

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.
