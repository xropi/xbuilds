# Welcome to WXL: Windows Experience on Linux.

> **Preview build — please do not share.**
> This is an early release for people I gave it to personally.
> Please do not pass it on, upload it, or post it anywhere yet.
> A public release will come later. The legal terms are in `LICENSE.txt`.

WXL is here to rescue the poor souls forced to endure raw, unforgiving Linux.
No more typing paths. No more memorizing commands. No more suffering.
Just pure joy while you watch others wrestle with Bash, vim, emacs, ed, nano and friends.


# edx

A truecolor text editor for the terminal, with the keys you already know
from Windows editors. No modes, no commands to learn: `Ctrl+S` saves,
`Ctrl+C` copies, `Ctrl+Z` undoes, `Shift+arrows` select.

It is also the viewer and editor behind ccx: `F3` and `F4` in a ccx panel
open the file in edx.

Linux has some respectable editors — gedit, Sublime Text and VS Code, to name
a few — but none of them runs in a terminal (TUI), and their workflow leans on
the mouse.

Features

- easy QUIT: ctrl+q, Esc twice, or click the red X in the top-right corner
- the menu: ctrl+f9, or click the ≡ in the top-left corner
- **F1** shows every key; **Ctrl+F9** opens the menu.
- Tabs: open several files at once, one tab each.
- Panes: View menu → New pane right / left / below / above. Panes live inside
  a tab, as in Windows Terminal: each tab has its own layout. Drag the
  line between two panes to resize them. In a tab with several panes,
  opening a file puts it in the focused pane; otherwise it gets a new tab.
  `Ctrl+Alt+P` / `Ctrl+Alt+N` open a file / a new empty one in a new
  pane instead, cutting the focused pane's longer side in half.
  `Alt+W` / `A` / `S` / `D` move to the pane above / left / below /
  right; `Alt+Home` / `Alt+End` to the previous / next pane. `Ctrl+Alt+W` / `A` / `S` / `D` open a new pane on that side:
  pick a file, or Enter on "(empty)" for a new empty one.
  `Ctrl+Alt+Shift+W` / `A` / `S` / `D` resize the pane, as in Windows
  Terminal: they move its edge up / left / down / right.
- Mode menu: `Ctrl+\` lists rare actions and modes; a second key picks
  one. `A` pane activation: the arrows (or `W` / `A` / `S` / `D`) move
  to another pane. `S` pane resize: the arrows move the pane's edge.
  `Enter` keeps the change, `Esc` puts it back. The rows are
  `keybindings.mode_menu` in `config.yml`: any action, with its key.
- Folder panel: Ctrl+Alt+`, or View menu → Folder panel. The folder tree on the left,
  the files of the chosen folder beside it; Enter or a double click
  opens a file. The arrows move as in ccx: Left goes up a folder,
  Right goes into one. Type a name to jump to it.
- Markdown preview: a `.md` file opens with its rendered form on the
  right, updated as you type and scrolled along with the text. Every
  pane with a `.md` file has its own. Alt+M, or View menu → Markdown,
  steps the pane through three views: source and render, source only,
  render only. `markdown_preview.view` sets the first one. Click
  the preview (or Alt+End) to scroll it with Up/Down, PgUp/PgDn,
  Home/End, the wheel, a middle-drag or its own scrollbar; the text
  follows it. Its line numbers are the source file's, so they skip
  the lines the render drops.
  Left/Right pan long code lines and wide tables. Esc gives the keys
  back to the text. In the viewer (`--viewer`) the rendered form fills
  the pane alone and has the keys; `markdown_preview.viewer_view`
  changes that. Typing there starts a search: the matches are marked in the
  preview too, and it scrolls to the current one.
- Pictures in the Markdown preview: formulas (`$$ … $$`, a ```` ```math ````
  block), PlantUML diagrams (```` ```plantuml ````), SVG (an `<svg>` block,
  or an image link to a `.svg` or `.png` file) show as pictures on a
  terminal that draws Sixel images (Windows Terminal 1.22 or newer).
  The programs that make them: `sudo apt-get install plantuml
  librsvg2-bin texlive-latex-base dvipng` (the binary release has this
  in `linux/ext-deps-install.sh`). A block whose program is missing
  or fails stays text, with a line under it that says why.
  `markdown_preview.media` holds the commands; a picture
  partly scrolled out of the preview shows a note until it is in sight.
- Everything works from the keyboard. The mouse is optional but fully
      supported: click, drag to select, double-click for a word, wheel to
      scroll, middle-drag to pan, right-click to copy the selection (or to
      paste when nothing is selected).
- Several carets at once: type, delete and paste on many lines together.
- Search as you type, with case, whole-word, `\n`/`\t` escapes and regex.
	Past searches are listed as you type.
- Search and replace, in the whole file or only in the selection.
- Syntax highlighting for most languages.
- The other matches of the word under the caret light up, so you see where
	else it is used.
- For C and C++: go to a definition, function signatures and member lists,
	and errors marked while you type (needs clangd, see below). The clangd
	panel shows the caret row's problems in full.
- Line markers, bracket matching, move lines up and down.
- Compare your changes with the last git commit, side by side. A strip
	beside the scrollbar marks the rows added, changed and deleted since.
- Special characters: tabs, line ends, characters above ASCII and invisible
	ones can be shown (View menu → Special characters).
- 24-bit color and animations.

The full list is in [feature-list.md](feature-list.md).

## Install

You need two files from the release folder:

- `edx.tar.gz` — the program and its installer
- `extract.sh` — unpacks the tarball and runs the installer

Put both in one directory on the target machine, then run:

```sh
sh extract.sh
```

It works on any Linux with glibc 2.28 or newer (any distro from 2018 on).
Use `sh extract.sh`, not `./extract.sh`: the file may have lost its exec bit
on the way over, and `sh` does not need it.

What it installs:

- the `edx` binary into `~/.local/bin`
- a PATH block in `~/.local/share/dev-wxl.sh`

At the end it offers to add one line at the **end** of your `~/.bashrc`, so
`~/.local/bin` is on your PATH (`Enter` means yes). Without a terminal it
only prints the line:

```sh
. "$HOME/.local/share/dev-wxl.sh"
```

Installer options (pass them to `extract.sh`):

| Option         | What it does                                      |
| -------------- | ------------------------------------------------- |
| `--prefix DIR` | put the binary in `DIR` instead of `~/.local/bin` |
| `--system`     | install for every user (needs `sudo`), see below  |
| `--no-install` | only unpack, do not install                       |

**For every user:** `sudo sh extract.sh --system`. The binary goes to
`/usr/local/bin`, and one block goes into `/etc/bash.bashrc`, so no user has to edit anything. A
user's own install still wins over the system one.

**Uninstall:**

```sh
sh ~/.local/share/wxl/uninstall.sh edx
sudo sh /usr/local/share/wxl/uninstall.sh edx     # a --system install
```

It removes only the files the installer wrote, and only if nobody changed
them since.

**For the C/C++ features** you also need `clangd`, which the installer
cannot supply. Install it from your distro, e.g.
`sudo apt-get install clangd`. Everything else works without it.

## Starting

```sh
edx file.txt                 # edit a file (it may not exist yet)
edx a.cpp b.h                # two files, one tab each
edx main.cpp:34              # open at line 34
edx --viewer log.txt         # read-only
```

In the viewer, just type to search: the find box opens with the typed
text and jumps to the first match. Enter or Esc closes it; F3 and
Shift+F3 step on.

The viewer follows the file: when it changes on disk, edx reloads it and
the text flashes red, then white. `Ctrl+Shift+R` (or File → Auto-refresh)
switches this off and on; edx remembers the choice. With it off, a `⟳`
in the title says the file changed, and `Ctrl+R` reloads.

---

# Sets of defaults: `wt`, `x`, `terminator`, `kitty`

edx ships four sets of defaults:

- `wt` — keys that work in a stock Windows Terminal. Windows Terminal
  keeps some keys for itself, and those never reach edx. This is the
  default.
- `x` — the author's own set, made for a Linux terminal.
- `terminator` and `kitty` — the `x` set, moved off the keys those two
  terminals keep for themselves.

Pick one with the environment variable `WXL_DEFAULTS`. It works for every
WXL app at once (ccx, edx, cpx, searchx, trx, hex):

```sh
export WXL_DEFAULTS=x      # Linux: put it in ~/.bashrc
setx WXL_DEFAULTS x        # Windows: new windows get it
```

- `WXL_DEFAULTS` not set, or set to anything other than `x`, `wt`,
  `terminator` or `kitty`: the app uses `wt`.
- `--defaults <set>` picks a set for one run.
- **View → Keys for a terminal…** lists the sets and switches to the one
  you pick. The pick is saved in `~/.config/wxl/state.yml` and holds
  for every WXL app. On the first run the set for the terminal edx
  detects (Windows Terminal, Terminator or kitty) is saved.
- Order: `--defaults`, then `WXL_DEFAULTS`, then the saved set, then the
  detected terminal, then `wt`.
- When the terminal is unknown, or the set in use is not its set, edx
  says so in a box at start: `C` opens the list, `D` turns the box off
  for good.
- `--no-config` ignores `WXL_DEFAULTS` and uses `wt`, unless you also give
  `--defaults`.
- Your `config.yml` applies on top of either set.
- The F1 sheet, `--help` and `--keys` show which set is active, and why.

The key tables below show the `x` keys. In `wt` these are different:

| What                                            | `x`                                                       | `wt`                             |
| ----------------------------------------------- | --------------------------------------------------------- | -------------------------------- |
| Carets: stack up / down (back to undo)          | `Alt+Shift+Up` / `Alt+Shift+Down`                         | `Ctrl+Alt+Up` / `Ctrl+Alt+Down`  |
| Move the line up / down                         | `Ctrl+Shift+Up` / `Ctrl+Shift+Down`                       | `Alt+PgUp` / `Alt+PgDn`          |
| Select to the start / end of the file           | `Ctrl+Shift+Home` / `Ctrl+Shift+End`                      | `Ctrl+Alt+Home` / `Ctrl+Alt+End` |
| Not bound in `wt` (Windows Terminal takes them) | `Ctrl+Shift+F` for replace, `Ctrl+Insert`, `Shift+Insert` | —                                |

In `terminator` and `kitty` these differ from `x`:

| What                                  | `x`                                    | `terminator`                       | `kitty`                          |
| ------------------------------------- | -------------------------------------- | ---------------------------------- | -------------------------------- |
| Move the line up / down               | `Ctrl+Shift+Up` / `Ctrl+Shift+Down`    | `Alt+PgUp` / `Alt+PgDn`            | `Alt+PgUp` / `Alt+PgDn`          |
| Select a word left / right            | `Ctrl+Shift+Left` / `Ctrl+Shift+Right` | `Ctrl+Alt+Shift+Left` / `Right`    | `Ctrl+Alt+Shift+Left` / `Right`  |
| Select to the start / end of the file | `Ctrl+Shift+Home` / `Ctrl+Shift+End`   | same as `x`                        | `Ctrl+Alt+Home` / `Ctrl+Alt+End` |
| Redo                                  | `Ctrl+Y`, `Ctrl+Shift+Z`               | `Ctrl+Y`                           | `Ctrl+Y`                         |
| Replace                               | `Ctrl+H`, `Ctrl+Alt+F`, `Ctrl+Shift+F` | `Ctrl+Alt+F`                       | `Ctrl+H`, `Ctrl+Alt+F`           |
| Help                                  | `F1`, `Shift+F1`                       | `Shift+F1`                         | same as `x`                      |
| Next / previous tab                   | `Ctrl+PgDn` / `Ctrl+PgUp`              | `Ctrl+Alt+PgDn` / `Ctrl+Alt+PgUp`  | same as `x`                      |
| Delete a word left                    | `Ctrl+Backspace`                       | `Alt+Backspace`                    | same as `x`                      |
| Back / forward after a jump           | `Alt+Backspace` / `Ctrl+Alt+Backspace` | `Ctrl+Alt+Left` / `Ctrl+Alt+Right` | same as `x`                      |
| Signature of the call                 | `Ctrl+Enter`                           | `Alt+Enter`                        | same as `x`                      |
| List what fits at the caret           | `Ctrl+Shift+Enter`                     | `Ctrl+Space`                       | `Ctrl+Alt+Enter`                 |
| To the bracket one level out          | `Ctrl+[`                               | `Ctrl+Alt+]`                       | same as `x`                      |
| Viewer: auto-refresh on / off         | `Ctrl+Shift+R`                         | `Ctrl+Alt+R`                       | `Ctrl+Alt+R`                     |
| Not bound                             | —                                      | `Shift+Insert`                     | `Shift+Insert`                   |

Terminator sends keys the old way, without modifier details, so a few
keys cannot reach edx there and are not bound. Each has another way in:

- re-read the config (`Ctrl+Alt+Shift+R`): the File menu;
- the folder panel and the clangd panel (`Ctrl+Alt+\`` and
  `Ctrl+Alt+Shift+\``): the View menu;
- resize a pane (`Ctrl+Alt+Shift+W` / `A` / `S` / `D`): the mode menu's
  pane resize (`Ctrl+\`, then `S`), or the View menu's Pane edge rows;
- a new pane above / left (`Ctrl+Alt+W` / `A`, which Terminator keeps
  for its titles): the View menu.

---

# Features and their default keys

Press **F1** at any time for the full list inside edx. It shows *your*
keys, not these, if you rebound anything. `edx --cheatsheet` prints it as
text.

## Files and tabs

| What                                                         | Key                                   |
| ------------------------------------------------------------ | ------------------------------------- |
| Save (asks for a name when there is none)                    | `Ctrl+S`                              |
| Save all tabs                                                | `Alt+Shift+S`                         |
| Open a file (a ccx-style file panel)                         | `Ctrl+O`                              |
| New empty tab                                                | `Ctrl+N`                              |
| Open a file in a new pane                                    | `Ctrl+Alt+P`                          |
| New empty pane                                               | `Ctrl+Alt+N`                          |
| Close this pane (its last pane: the tab)                     | `Ctrl+W`                              |
| Close all tabs, leaving one empty tab                        | File menu                             |
| Next / previous tab                                          | `Ctrl+PgDn` / `Ctrl+PgUp`             |
| Tab 1 to 9                                                   | `Alt+1` .. `Alt+9`                    |
| A tab: click / middle-click (close) / right-click (its path) | mouse                                 |
| Reload the file from disk                                    | `Ctrl+R`                              |
| Quit (asks about each unsaved tab)                           | `Ctrl+Q`, click the red `X` top right |
| The menu: File / Edit / Code / View                          | `Ctrl+F9`, or `Alt+F` / `E` / `C`     |
| New pane above / left / below / right                        | `Ctrl+Alt+W` / `A` / `S` / `D`        |
| Pane above / left / below / right                            | `Alt+W` / `A` / `S` / `D`             |
| Previous / next pane                                         | `Alt+Home` / `Alt+End`                |
| Move the pane's edge up / left / down / right                | `Ctrl+Alt+Shift+W` / `A` / `S` / `D`  |
| Zoom a pane: it fills the tab, and back                      | `Alt+Z`                               |
| Mode menu: pane activation / pane resize                     | `Ctrl+\`, then `A` / `S`              |
| Open a recent file: new pane (Enter) or tab                  | File menu, its digit, then `P` / `T`  |
| Forget a recent file                                         | File menu, on its row: `Del`          |
| Folder panel: show / hide                                    | ``Ctrl+Alt+` ``                       |
| Re-read `config.yml` without restarting                      | `Ctrl+Alt+Shift+R`                    |

**Esc twice quits.** `Esc` first drops what is active: extra carets, then
the selection, then the search highlight. When nothing is left, one more
`Esc` flashes the text red and waits one second; a second `Esc` in that
time quits. Any other key cancels it.

## Moving and the view

| What                                                      | Key                                    |
| --------------------------------------------------------- | -------------------------------------- |
| By word                                                   | `Ctrl+Left` / `Ctrl+Right`             |
| Line start / end                                          | `Home` / `End`                         |
| Document start / end                                      | `Ctrl+Home` / `Ctrl+End`               |
| Jump to the matching bracket                              | `Ctrl+]`                               |
| Jump to the bracket one level out                         | `Ctrl+[`                               |
| Back / forward to where a jump started (`F4`, `F3`, `F2`) | `Alt+Backspace` / `Ctrl+Alt+Backspace` |
| Scroll without moving the caret                           | `Ctrl+Up` / `Ctrl+Down`, wheel         |
| Scroll sideways                                           | `Ctrl`+wheel or `Alt`+wheel            |
| Pan by dragging                                           | middle drag (`pan_button`)             |
| Wrap long lines on / off                                  | `Alt+Shift+W`                          |
| Big clock in the corner on / off                          | `Ctrl+T`, ``Ctrl+` ``                  |
| Special characters: blinking on / off                     | `Alt+B`                                |

## Selecting and editing

| What                                              | Key                                 |
| ------------------------------------------------- | ----------------------------------- |
| Select while moving                               | `Shift` + any move key              |
| Select all                                        | `Ctrl+A`                            |
| Select with the mouse; a word / a line            | drag, double-click, triple-click    |
| Undo / redo                                       | `Ctrl+Z` / `Ctrl+Y`                 |
| Duplicate the line or selection                   | `Ctrl+D`                            |
| Delete the line                                   | `Ctrl+L`, `Alt+Del`                 |
| Move the line up / down                           | `Ctrl+Shift+Up` / `Ctrl+Shift+Down` |
| Indent / dedent the selected lines                | `Tab` / `Shift+Tab`                 |
| Delete a word before / after the caret            | `Ctrl+Backspace` / `Ctrl+Del`       |
| Toggle upper / lower case (selection or word)     | `Ctrl+U`                            |
| Toggle snake_case / camelCase (selection or word) | `Alt+U`                             |
| Insert / overwrite mode (the caret turns red)     | `Ins`                               |
| Sort, to ASCII, fix the indent, LF / CRLF         | Edit menu → Text                    |
| Carets: stack up / down (back to undo)            | `Alt+Shift+Up` / `Alt+Shift+Down`   |

## Clipboard

| What                                       | Key                                            |
| ------------------------------------------ | ---------------------------------------------- |
| Copy (no selection: the word at the caret) | `Ctrl+C`, `Ctrl+Ins`                           |
| Cut                                        | `Ctrl+X`, `Shift+Del`                          |
| Paste what edx copied                      | `Ctrl+V`, `Shift+Ins`                          |
| Paste from outside edx                     | your terminal's paste key, e.g. `Ctrl+Shift+V` |
| Right-click                                | copy with a selection, paste without one       |

Copy also reaches the system clipboard, through your terminal.

## Search and replace

| What                                       | Key                              |
| ------------------------------------------ | -------------------------------- |
| Search (starts with the word at the caret) | `Ctrl+F`                         |
| Next / previous match                      | `F3` / `Shift+F3`                |
| Case-sensitive / whole-word on / off       | `Alt+C` / `Alt+W` (in the box)   |
| Escapes (`\n`, `\t`, `\xHH`) / regex       | `Alt+E` / `Alt+X` (in the box)   |
| Pick a past search                         | `Up` / `Down`, then `Ctrl+Enter` |
| Delete a past search from the list         | `Up` / `Down`, then `Del`        |
| Close the box, keep the search             | `Esc`, `Enter`                   |
| Replace                                    | `Ctrl+H`                         |
| Replace this one and go to the next        | `Enter` (in the dialog)          |
| Replace all                                | `Alt+A` (in the dialog)          |
| Only in the selection / everywhere         | `Alt+S` (in the dialog)          |

The search options are remembered between sessions.

## Markers and git

| What                                      | Key               |
| ----------------------------------------- | ----------------- |
| Mark / unmark this line                   | `Ctrl+F2`         |
| Next / previous marked line               | `F2` / `Shift+F2` |
| Compare with the last git commit (in cpx) | `F6`              |

**C and C++ only** (needs clangd):

| What                                              | Key                   |
| ------------------------------------------------- | --------------------- |
| Go to where the name is defined                   | `F4`                  |
| Look up the name: the doc tool's answer, in a box | `Shift+F4`            |
| Insert a struct's fields below the line           | `Ctrl+F4`             |
| The signature of the call around the caret        | `Ctrl+Enter`          |
| What fits here — members after `.` / `->`, etc.   | `Ctrl+Shift+Enter`    |
| Check the file and mark its errors                | `Ctrl+Shift+F4`       |
| The clangd panel: the row's problems in full      | ``Ctrl+Alt+Shift+` `` |

Errors are also marked by themselves when you stop typing. The hint box
also opens by itself after `.`, `->`, `::`, `(` and `{`.

clangd needs a `compile_commands.json` to know how your project is built.
Name it once for all files with `doc.compile_commands` in the config.
Without it, edx searches for it:
2 folders deep below the file's folder, then below each parent folder, up to
the folder holding `.git`. `doc.search_depth` and `doc.top_level_markers`
change the depth and where it stops.

---

# Settings

Config file: `~/.config/edx/config.yml`.
It starts as `{}` and edx never writes it again. Next to it:

- `win-term-config.yml`, `x-config.yml`, `terminator-config.yml` and
  `kitty-config.yml` — every setting with its shipped value, one file
  per set of defaults. Rewritten on each start, so they are never out of
  date. Copy the lines you want from the file for your terminal.

Settings for every WXL app at once go in `~/.config/wxl/config.yml`.
It sits under each app's own `config.yml`: a key there applies to every
WXL app, and an app's own file still wins for that app. Beside it,
`example-config.yml` lists the settings all the apps share, with a
comment on each key: the typing flash (`type_flash`) and the key demo
(`demo_keys`). It is rewritten on every start and never read, so copy
the lines you want into `wxl/config.yml`:

```yaml
{
    # a slower, orange typing flash, in every app
    type_flash: { color: "#ffaf00", fade_seconds: 2.0, },
}
```

If edx cannot use your `config.yml` (broken YAML, a bad value, an unknown
key), it starts on the shipped defaults and shows what was wrong in a box
over the first screen. Press `Enter` to close it.

The file is YAML. `#` starts a comment, and most values need no quotes:

```yaml
{
    # I like tabs
    tab_use_spaces_bool: 0,
}
```

A value with `#`, `:`, `,` or brackets in it needs quotes (`"#202020"`).

Some settings worth knowing:

| Setting               | Default    | What it does                                                              |
| --------------------- | ---------- | ------------------------------------------------------------------------- |
| `tab_width`           | `4`        | used when the file's own indent does not tell                             |
| `tab_use_spaces_bool` | `1`        | `Tab` inserts spaces; `0` = a tab character                               |
| `auto_indent_bool`    | `1`        | a new line keeps the indent of the one above                              |
| `wrap_bool`           | `0`        | wrap long lines                                                           |
| `line_numbers_bool`   | `1`        | the line numbers on the left                                              |
| `scrollbar_bool`      | `1`        | the scrollbar on the right                                                |
| `mouse_bool`          | `1`        | mouse support; `0` gives selection back to the terminal                   |
| `scroll_lines`        | `3`        | lines per wheel step                                                      |
| `syntax_bool`         | `1`        | syntax highlighting                                                       |
| `fallback_language`   | `""`       | language when neither the file name nor the text tells; `""` = plain text |
| `confirm_quit_bool`   | `1`        | ask before quitting with unsaved changes                                  |
| `collapse_quits_bool` | `1`        | `Esc` twice quits; `0` = `Esc` never quits                                |
| `soft_cursor_bool`    | `1`        | edx draws the caret itself; `0` = the terminal's cursor (`cursor_style`)  |
| `big_clock_bool`      | `1`        | the big clock                                                             |
| `big_clock_format`    | `%H:%M:%S` | its format                                                                |

Wrap, the big clock, the search options and past searches, the viewer's
auto-refresh and the recent files are saved to `state.yml` when you
change them, and win over the config file next time.

# Command line

```sh
edx FILE[:LINE] ...     # edit files, one tab each
edx --viewer FILE       # read-only
edx --search STR FILE   # start on the first match of STR
                        #   --search-case, --search-word,
                        #   --search-mode normal|extended|regex
edx --config PATH       # read this config file too
edx --no-config         # shipped defaults only
edx --defaults x        # a set of defaults, for this run
edx --demo-keys         # show each key and mouse click, for recordings
edx --keys              # report every binding
edx --cheatsheet        # the F1 sheet as plain text
edx --version           # the commit this build came from
```

---

- Opening this README was your last hurdle. See you next time in edx.
