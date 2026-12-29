# Walden

Walden organizes journal entries as LaTeX files and compiles them into a PDF.

## Install

Install with `pip install walden`. Run `walden --help` to see the available options.

## Write your first entry

```sh
walden --create Travel
walden --list
walden --today Travel
walden --build Travel
```

The first command creates the journal. On later days, run `walden --today Travel` again to create or reopen that day's entry. Save the file and close the editor before building the PDF.

| Command | Short form | What it does |
| --- | --- | --- |
| `walden --create NAME` | `-c NAME` | Create a journal. Quote names containing spaces. |
| `walden --list` | `-l` | List registered journal names. |
| `walden --today NAME` | `-t NAME` | Open today's entry in your editor. |
| `walden --build NAME` | `-b NAME` | Compile a journal with at least one entry. |
| `walden --delete NAME` | `-d NAME` | Remove the journal directory and its contents without a confirmation prompt. Back it up first. |

Use one command per invocation. The configuration file is `~/.config/walden/walden.conf`. By default, journal directories live under `~/journals/`, with names lowercased and spaces replaced by underscores.

## Editor and PDF requirements

- Set `EDITOR` to an editor executable available on your system. Walden defaults to `vim` and passes the entry path as a single argument. Use an executable name or path without extra flags.
- Building requires `pdflatex` on your PATH. The example above writes `~/journals/travel/log.pdf`.
- Open the PDF with your system's viewer. The current CLI lists `--view` in its help but does not implement it.

## TODO

- Change the default journal directory
- Allow journal import and export
- Add a plug-in system for features such as weather or a question of the day
