# Gilded Index

Gilded Index is a workflow helper built in Rust that keeps a list of Inventory Log in a JSON Lines Store file and finds them with Priority Sorter. It opens in a browser window, also works from the terminal, has no dependencies and is covered by tests.

**Works on:** Windows, macOS and Linux. **Edition:** Python, native desktop window (tkinter).

## What it does

| Part | Choice | What it does |
| --- | --- | --- |
| Keeps | Inventory Log | Local item quantity and location catalog |
| Saves as | JSON Lines Store | Human-readable local file with one JSON object per line |
| Search | Priority Sorter | Rank entries by urgency or count |
| Look | Monospace | Everything in a typewriter face |
| Theme | Forest Calm | Accent colour #34D3BB |

## Use

You need [Python](https://www.python.org/downloads/) 3.9 or newer with tkinter, which is included in the
standard installers for Windows and macOS. On Linux install it with `sudo apt install python3-tk`.
Nothing else is needed. In this folder:

```bash
python3 main.py
```

A window opens. Type an entry, press Add, and use the search box to find entries again.
Your data is saved in a folder named `.gilded-index` in your home folder; use `--data FOLDER` to change it.

For the terminal:

```bash
python3 main.py add "my first entry" --tag demo
python3 main.py list
python3 main.py remove 1
```

Run `python3 main.py --help` for every option.

## Development

```bash
python3 -m unittest discover -s tests
python3 main.py --smoke
```

## License

MIT, see [LICENSE](LICENSE).
