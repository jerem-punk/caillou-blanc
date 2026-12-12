# CAILLOU BLANC

![logo](logo.png)

----------------

Disclaimer: vibecoded but cool.

------------

A tiny Zsh / Oh My Zsh plugin to jump back to directories from your
Atuin history.

`caillou-blanc` reads the `cwd` values from Atuin's SQLite database, sorts
them by most recent visit, displays them through `fzf`, shows a preview
with recent Atuin commands and `eza`, and lets you either jump to the
selected directory or insert it into the current command line.

The idea is simple: your shell already knows where you've been, so
jumping back there should be instant.

## Features

-   Uses your Atuin history as the source of truth.
-   One entry per directory, sorted by most recent visit.
-   Fuzzy search with `fzf`.
-   Directory preview powered by `eza`.
-   Automatically adapts the preview layout to the terminal size.
-   Keyboard shortcut (`Alt+d`) via a ZLE widget.

![youhou](intro.jpg)

## Requirements

-   zsh
-   Atuin
-   sqlite3
-   fzf
-   eza

## Installation (Oh My Zsh)

Clone the repository:

``` bash
git clone https://github.com/jerem-punk/caillou-blanc \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/caillou-blanc
```

Enable the plugin:

``` zsh
plugins=(
  git
  fzf
  caillou-blanc
)
```

Reload your shell:

``` bash
source ~/.zshrc
```

## Usage

Press:

``` text
Alt+d
```

Select a directory and press Enter.

If the Zsh command line is empty, the widget changes directory
immediately and refreshes the prompt.

If the Zsh command line is not empty, the widget inserts the selected
directory at the cursor position instead of running `cd`. The inserted
path is shell-quoted when needed and always ends with `/`.

The interactive directory picker can also be invoked manually:

``` zsh
atuin-select-dir
```

## How it works

The SQLite query generates three tab-separated fields:

1.  Last visit date (colored)
2.  Readable directory (`~` instead of `$HOME`)
3.  Real absolute directory

`fzf`:

-   displays fields 1 and 2,
-   searches only field 2,
-   returns only field 3.

This avoids any parsing with `cut`, `sed` or `awk` after selection.

## Configuration

By default, the plugin uses:

``` text
~/.local/share/atuin/history.db
```

Override it if needed:

``` zsh
export ATUIN_DB=/path/to/history.db
```

## Default key binding

``` text
Alt+d
```

The binding invokes the `caillou-blanc-widget` ZLE widget.

Its behavior depends on the current Zsh buffer:

-   empty command line: `cd` into the selected directory and refresh the prompt
-   non-empty command line: insert the selected directory into the command line, with a trailing `/`

## License

MIT
