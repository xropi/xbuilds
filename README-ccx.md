# Welcome to WXL: Windows Experience on Linux.

> **Preview build — please do not share.**
> This is an early release for people I gave it to personally.
> Please do not pass it on, upload it, or post it anywhere yet.
> A public release will come later. The legal terms are in `LICENSE.txt`.

WXL is here to rescue the poor souls forced to endure raw, unforgiving Linux.
No more typing paths. No more memorizing commands. No more suffering.
Just pure joy while you watch others wrestle with Bash.


# ccx

An integrated suite of sophisticated TUI tools, powerful on their own and even
better together, that fix Linux's infamous weaknesses and usability issues.


A two-panel file manager (mc / Total Commander style) pinned above a **real
shell console**. The panels sit on top, and your shell fills the rest of the
screen. You never leave the shell to browse, and you never leave the panels
to type a command: one screen holds the whole workflow.

Features

- easy QUIT: ctrl+q or ctrl+d, or click the red X in the top-right corner
- the menu bar: F10, or click the ≡ in the top-left corner, with every action and its key
- two quick menus: `Ctrl+Space` for files, `Ctrl+Alt+Space` for the view
- **F1**, or a click on *Help*, shows every key with context.
- No more typing paths or file names, and no guessing full paths.
- Full select / copy / paste on the command line, with the usual keys:
  `Shift+Left/Right`, `Ctrl+Shift+Left/Right`, `Ctrl+C/V/X`.
- Integrated file panel and permanent console for smooth and rich console experience.
- Stop guessing full paths; just pick what you need from the top panel.
- Tab completion, taken to the next level. Type '*' wildcards anywhere
	in a name and choose from a list of matching files that narrows as you type.
- Familiar editing on the command line. Select with Shift+Left/Right and Ctrl+Shift+Left/Right,
	then cut, copy and paste with Ctrl+X, Ctrl+C and Ctrl+V.
- Command history list. Narrow it down instantly with wildcards.
- Panel and shell stay in sync. Navigating a panel moves the shell with it,
	even while you're composing a command, and vice versa: when a command
	changes the directory, the active panel follows.
- Fully configurable key bindings. Any Ctrl, Shift and Alt combination is supported.
- 24-bit color
- colored animations and effects.

The full list is in [feature-list.md](feature-list.md).


The console is your own shell, not a copy of one. `cd`, `export`, aliases,
`.bash_history` and Up-recall all work, because your shell is what runs the
command.

This README is for the **binary release**: one Linux program, no Python
needed. To run ccx from its Python source instead, see `README-py.md`.

## Install

You need two files from the release folder:

- `ccx.tar.gz` — the program and its installer
- `extract.sh` — unpacks the tarball and runs the installer

Put both in one directory on the target machine, then run:

```sh
sh extract.sh
```

It works on any Linux with glibc 2.28 or newer (any distro from 2018 on).
Use `sh extract.sh`, not `./extract.sh`: the file may have lost its exec bit
on the way over, and `sh` does not need it.

What it installs:

- the `ccx` binary into `~/.local/bin`
- the `ccx` shell function and its files into `~/.local/share/ccx/`
- ccx's block in `~/.local/share/dev-wxl.sh`

At the end it offers to add one line at the **end** of your `~/.bashrc`
(`Enter` means yes). Without a terminal it only prints the line:

```sh
. "$HOME/.local/share/dev-wxl.sh"
```

Open a new shell, then type `ccx`. It has to be a shell function, because
only a function can change the directory of the shell you are typing in.
That is what lets ccx leave you in the panel's directory when you quit.

Installer options (pass them to `extract.sh`):

| Option         | What it does                                      |
| -------------- | ------------------------------------------------- |
| `--prefix DIR` | put the binary in `DIR` instead of `~/.local/bin` |
| `--system`     | install for every user (needs `sudo`), see below  |
| `--no-install` | only unpack, do not install                       |

**For every user:** `sudo sh extract.sh --system`. The binary goes to
`/usr/local/bin`, the shared files to `/usr/local/share/wxl/`, and one block
goes into `/etc/bash.bashrc`, so no user has to edit anything. A user's own
install still wins over the system one.

**Start ccx in every new shell** (optional): uncomment the last line of
`~/.local/share/dev-wxl.sh`. It must stay last, because ccx hosts a shell,
and nothing below that line runs until ccx exits. A ccx started this way
closes the terminal when you quit with `Ctrl+D`; `Ctrl+Q` leaves you at
the shell.

**Uninstall:**

```sh
sh ~/.local/share/wxl/uninstall.sh ccx
sudo sh /usr/local/share/wxl/uninstall.sh ccx     # a --system install
```

It removes only the files the installer wrote, and only if nobody changed
them since.

## The screen

```
┌ left panel ────── 10:42:07 ┬ right panel ─── 2026-08-31 ┐
│ files                      │ files                      │
├────────────────────────────┴────────────────────────────┤
  your shell, full width, dimmed while a panel has focus
  $ _
```

The clock lives in the two panels' top-right corners: time on the left
panel, date on the right. The machine's name takes turns with the date:
2 seconds of the name, half a second of the date. With a tint (`machine` in
`wxl/config.yml`), this corner has the tint's `start` color.

---

# Sets of defaults: `wt`, `x`, `terminator`, `kitty`

ccx ships four sets of defaults:

- `wt` — keys that work in a stock Windows Terminal. Windows Terminal
  keeps some keys for itself, and those never reach ccx. This is the
  default.
- `x` — the author's own set, made for a Linux terminal.
- `terminator` and `kitty` — for those two terminals.

`x` is the base of all four. An action whose key some terminal keeps for
itself has a second key, and both work in every set. The sheet and the menus
show the first key that your terminal sends. ccx only guesses which keys that
is, from the terminal's default settings: a key it does not show still works
when it arrives.

Pick one with the environment variable `WXL_DEFAULTS`. It works for every
WXL app at once (ccx, edx, cpx, searchx, trx, hex):

```sh
export WXL_DEFAULTS=x      # Linux: put it in ~/.bashrc
setx WXL_DEFAULTS x        # Windows: new windows get it
```

- ccx also lets you pick a set in the view menu (`Ctrl+Alt+Space`, `K`).
  The pick is saved in `~/.config/wxl/state.yml` and holds for every
  WXL app. On the first run the set for the terminal it detects
  (Windows Terminal, Terminator or kitty) is saved.
- Order: `--defaults <set>` for one run, then `WXL_DEFAULTS`, then the saved
  set, then the detected terminal, then `wt`.
- When the terminal is unknown, or the set in use is not the one for the
  terminal detected, ccx says so in a box at start. `C` in that box
  opens the list of sets; `D` turns the box off for good, in every WXL
  app.
- `--no-config` ignores `WXL_DEFAULTS` and uses `wt`, unless you also give
  `--defaults`.
- Your `config.yml` applies on top of either set.
- The F1 sheet, `--help` and `--keys` show which set is active, and why.
  `--keys` lists every key, also the ones your terminal may keep.

The key tables below show the `x` keys. These actions have a second key:

| What                                             | First key                            | Second key                                     | The second key is for |
| ------------------------------------------------ | ------------------------------------ | ---------------------------------------------- | --------------------- |
| Help                                             | `F1`                                 | `Shift+F1`                                     | `terminator`          |
| Panels off / on                                  | `Ctrl+Backspace`                     | `Ctrl+Alt+O`                                   | `terminator`          |
| Enter a folder or run a file                     | `Shift+Enter`                        | `Alt+Enter`                                    | `terminator`          |
| Show a result in the other panel                 | `Shift+Enter`                        | `Alt+Enter`                                    | `terminator`          |
| Put a history entry on the line                  | `Ctrl+Enter`                         | `Alt+Enter`                                    | `terminator`          |
| Scroll the console half a pane                   | `Ctrl+PgUp` / `Ctrl+PgDn`            | `Ctrl+Alt+PgUp` / `Ctrl+Alt+PgDn`              | `terminator`          |
| Parent directory / follow, from panel or console | `Alt+Shift+Left` / `Alt+Shift+Right` | `Ctrl+Alt+Shift+Left` / `Ctrl+Alt+Shift+Right` | `wt`                  |
| Focus the console / back to the panels           | `Alt+Shift+Down` / `Alt+Shift+Up`    | `Ctrl+Alt+Shift+Down` / `Ctrl+Alt+Shift+Up`    | `wt`                  |

Only these keys differ between the sets:

| What                                            | `x`                         | `wt`             | `terminator`, `kitty`                |
| ----------------------------------------------- | --------------------------- | ---------------- | ------------------------------------ |
| Redo on the command line                        | `Ctrl+Shift+Z`              | same as `x`      | also `Ctrl+Y`                        |
| Select a word (command line, console selection) | `Ctrl+Shift+Left` / `Right` | same as `x`      | also `Ctrl+Alt+Shift+Left` / `Right` |
| Delete a word left, in an input field           | `Ctrl+Backspace`            | same as `x`      | `terminator`: also `Alt+Backspace`   |
| Leave a results listing                         | `Left`                      | also `Backspace` | same as `x`                          |

GNOME and Xfce move the window with `Ctrl+Alt+Shift+arrows`, so that key does
not reach ccx there.

Terminator sends keys the old way, without modifier details. So a few
keys cannot reach ccx there at all, such as Enter with Ctrl or Shift. The
second keys above stand in for them; the size of every folder is in the View
menu there.

In tmux, keys such as `Ctrl+Enter` and `Shift+Enter` arrive as a plain
`Enter` while its option `extended-keys` is off, and off is the default. ccx
tells you so at the start, until you pick *Don't show again*. Put this line in
`~/.tmux.conf`:

```
set -s extended-keys on
```

`Alt+Shift` and `Ctrl+Shift` also switch the keyboard layout in Windows
when more than one input language is installed. To stop that: Settings →
Time & language → Typing → Advanced keyboard settings → Input language
hot keys → Not Assigned.

---

# Features and their default keys

Press **F1** at any time for the same list inside ccx. It shows *your*
keys, not these, if you rebound anything. `ccx --cheatsheet` prints it as
text.

## The menu bar

`F10`, `Ctrl+F9` or a click on the ≡ opens it, from a panel and from the console. It holds
every action, also those with no key, and shows each action's key. So you can
do everything without knowing a key.

- The arrows move, `Enter` runs a row, `Esc` closes the menu.
- An underlined letter runs its row. A row's own key works too.
- A tick shows a setting that is on.
- A grey row cannot run now.
- From the console, a row for a panel acts on the linked panel.
- Your own `panel_tools` are at the end of *Tools*.
- Some terminals keep `F10` for their own menu: use `Ctrl+F9` there.
- A running command gets both keys, as every key.

## The quick menus

Press the opening key, then one second key. If you wait, a list shows the
second keys. Both menus open from a panel and from the console. A running
command gets these keys itself.

`Ctrl+Space`, the files menu:

| Second key          | What                                                 |
| ------------------- | ---------------------------------------------------- |
| `Space`             | complete the word on the command line, as `Tab` does |
| `1`-`9` `0` `-` `=` | what `F1`-`F12` do                                   |
| `N` / `P`           | copy the names / the full paths                      |
| `D` / `F`           | the same, with size, date, permissions and owner     |
| `U`                 | your own commands                                    |
| `R`                 | rename the marked entries (mrx)                      |
| `X`                 | make executable                                      |
| `A` / `T`           | add / take away permissions                          |
| `O` / `G`           | set the owner / the group                            |
| `L`                 | create a symlink                                     |
| `S`                 | ccx as root (sudo)                                   |

`Ctrl+Alt+Space`, the view menu:

| Second key      | What                                                   |
| --------------- | ------------------------------------------------------ |
| `S`             | the next sort order; the open list stays, for one more |
| `H`             | hidden files                                           |
| `B`             | sizes in bytes or K/M/G                                |
| `U`             | the drive readout's unit                               |
| `C`             | the big clock                                          |
| `K`             | keys for a terminal                                    |
| `I`             | idle periods                                           |
| `1`-`4`         | load layout slot 1-4                                   |
| `Q` `W` `E` `R` | save to layout slot 1-4                                |

The view menu's actions and multi-rename have no key of their own. To give one a
key, set it in `keybindings`, for example `keybindings: { panel: { toggle_hidden: ctrl+alt+h, }, }`.
In the `F1` sheet such a row shows the way through the menu.

`quick_menus` in the config holds the menus: change a key, remove a row with
`[]`, or add a row or a whole menu. `quick_menu_popup.delay_seconds` is the
wait before the list shows.

## Focus and panels

| What                                                                         | Key                                                              |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Focus the left / right panel                                                 | click it, or the menu bar, *Go*                                  |
| Focus the console                                                            | `Esc`, `Alt+Shift+Down`                                          |
| Back to the panels                                                           | `Esc`, `Alt+Shift+Up`                                            |
| Swap to the other panel                                                      | `Tab`; `Shift+Tab`, ``Alt+` `` or ``Alt+Shift+` `` from anywhere |
| From an empty prompt: swap the linked panel and focus it                     | `Tab`                                                            |
| Drive menu for the left / right panel (`Enter`: the other panel's directory) | `Alt+F1` / `Alt+F2`, or click the panel's top row                |
| Panels off — console takes the whole screen                                  | `Ctrl+Backspace`                                                 |
| Panels one row taller / shorter                                              | `Alt+PgDn` / `Alt+PgUp`                                          |
| Resize by mouse                                                              | drag the panels' bottom rule                                     |
| The big clock on / off                                                       | `Ctrl+Alt+Space`, `C`                                            |
| Quit (and `cd` the shell to the panel's directory)                           | `Ctrl+Q`, `Ctrl+D`, click the red `X` top right                  |

When you switch panels, the shell follows that panel's directory. So the
next command you type runs where you are looking. It does not follow while
you have a half-typed command line — a glance at the other panel should not
disturb your typing.

**Layout slots.** Save both panels' directories and cursors, then recall
them — even in a ccx running in another terminal pane.

| What              | Key                                    |
| ----------------- | -------------------------------------- |
| Load slot 1..4    | `Ctrl+Alt+Space`, then `1` .. `4`      |
| Save to slot 1..4 | `Ctrl+Alt+Space`, then `Q` `W` `E` `R` |

## Moving around

| What                                                                | Key                                                    |
| ------------------------------------------------------------------- | ------------------------------------------------------ |
| Move the cursor                                                     | `Up` / `Down`; `Shift+Up` / `Shift+Down` from anywhere |
| Page / first / last                                                 | `PgUp` / `PgDn` / `Home` / `End`                       |
| Enter a directory or archive                                        | `Right`                                                |
| Go up one directory                                                 | `Left`, `Backspace`, `Shift+Backspace`                 |
| Parent / enter, from the panel or the console                       | `Alt+Shift+Left` / `Alt+Shift+Right`                   |
| Enter a folder or run a file, from panel or console                 | `Shift+Enter`                                          |
| Go up, from the console                                             | `Shift+Backspace`; `Alt+Backspace` at an empty prompt  |
| Move / go up / enter, from an empty prompt; focus goes to the panel | `Up` / `Down` / `Left` / `Right`                       |
| Open: run a program, else the system's program for the file         | `Enter`                                                |
| Jump to a name by typing                                            | `Alt+<letter or digit>`, then plain letters            |
| Reload both panels                                                  | `Ctrl+R`                                               |
| Show / hide dotfiles                                                | `Ctrl+Alt+Space`, `H`                                  |
| Cycle sort (name / ext / size / date)                               | `Ctrl+Alt+Space`, `S`                                  |
| Cycle the free-space unit, both panels                              | `Ctrl+Alt+Space`, `U`                                  |
| Sizes as exact bytes / as K, M, G                                   | `Ctrl+Alt+Space`, `B`                                  |

**In a git repo** a coloured letter before each name shows its status:

- `M`: modified
- `A`: added
- `?`: untracked
- `U`: conflict
- `I`: ignored

A folder shows the strongest status inside it. Ignored files inside do not
count for that. A line over the listing shows
the repo, the branch, commits ahead and behind, and how many files of the
whole repo have each status. The branch is green. One word gives the state of
the repo: `clean` (green), `dirty` (red), `untracked` (blue: only untracked
files) or `conflict` (purple). `D` there counts the deleted files. The line
needs a panel with at least 4 rows for the listing. Local panels only.

A folder that is a git repo shows its state in the colour of its name, before
you enter it: green is clean, red is dirty, purple is a conflict. Orange is a
repo with only untracked files, or one that git has not answered for.

**Jumping to a name needs Alt.** A plain letter in a panel goes to the
shell instead: focus moves to the console and the letter starts a command
line there.

`Alt+<letter>` starts the jump and opens a list of the matching names. After
that plain letters narrow the list — you only need Alt for the first one.
The panel's cursor follows the selected row.

The coloured stripe shows how a name matches:

- blue: it starts with the pattern
- green: it contains the pattern
- purple: it has the letters in this order, with gaps (`cpn` finds
  `ccx_panel.py`); darker means more gaps. This starts at three letters.

The list has the panel's order. The best match is selected first: blue
before green before purple, then the nearest one from the cursor on.

| Key in the list              | What it does                                      |
| ---------------------------- | ------------------------------------------------- |
| `Up` / `Down`, `PgUp`/`PgDn` | choose a row                                      |
| `Tab`                        | the next row of the best colour                   |
| `Enter`                      | close the list, the cursor stays                  |
| `Shift+Enter`                | close the list and open the entry                 |
| `Esc`                        | close the list, the cursor goes back              |
| `Backspace`                  | delete a letter; on the last one, the same as Esc |

Any other panel key, such as `F5` or `Right`, closes the list and acts on the
entry. In Terminator, `Alt+Enter` stands in for `Shift+Enter`. A click
selects a row, and a click on the selected row closes the list. A letter
that matches nothing is still added, so you can backspace out of a typo.

## Marking files

| What                                         | Key                                      |
| -------------------------------------------- | ---------------------------------------- |
| Mark / unmark and step down                  | `Space`, `Ins`                           |
| Mark a page up / down                        | `Shift+PgUp` / `Shift+PgDn`              |
| Mark to the first / last entry               | `Shift+Home` / `Shift+End`               |
| Invert the mark under the pointer            | right-click                              |
| Give every row crossed the same mark         | right-drag                               |
| Invert all marks                             | `*`                                      |
| Mark / unmark every file with this extension | `+` / `-`, `Alt++` / `Alt+-`             |
| Count the size of every directory shown      | `Ctrl+Alt+Enter`, `Ctrl+Alt+Shift+Enter` |

## File operations

| What                                       | Key                                       |
| ------------------------------------------ | ----------------------------------------- |
| Copy marked entries to the other panel     | `F5`                                      |
| Same, with the mouse                       | drag onto the other panel                 |
| Copy, following symlinks to the real file  | `Ctrl+F5`                                 |
| Copy this one file beside itself, new name | `Shift+F5`                                |
| Symlink marked entries in the other panel  | `Ctrl+Alt+Shift+F5`                       |
| Move / rename to the other panel           | `F6`                                      |
| Rename this one entry in place             | `Shift+F6`                                |
| Delete marked entries                      | `F8`, `Del`; `Shift+Del` from the console |
| New directory                              | `F7`                                      |
| New file, opened in the editor             | `Shift+F4`                                |
| Pack marked entries into an archive        | `Alt+F5`                                  |
| Stop the running operation                 | `Esc`                                     |
| Pause / resume the running operation       | `P`                                       |

A long operation opens a progress box: a bar for the current file, a bar
for the whole job, and a speed graph. The file bar also shows the time
left on that file, at the speed of the last 5 seconds
(`op_progress_eta_window`, 0 hides it). The box appears only after 0.2 s, so a
fast rename never flashes a dialog at you. `Esc` cancels; what was already
copied stays, and the rest stays marked so you can retry. `P` pauses and
resumes (or click the buttons in the box).

When a file already exists at the destination, ccx asks — per file, never
once for a whole tree. Press the letter in brackets; a capital letter means
"all of them". `Enter` takes the default answer.

On Linux, when a copy, move, delete or a change of permissions or owner
fails with a permission error, the question also offers `u` (retry as root
with sudo) and `U` (sudo all). If sudo needs your password, ccx leaves the
screen for a moment and sudo asks for it; ccx never sees it. With `U`, each
later file is still tried as you first, and only a permission error retries
it as root.

A prompt that asks for a name or a path (`F5`, `F6`, `F7`, rename, …)
opens in a box. Under the text it lists your past answers, newest first:
`Down` / `Up` put one in the box, typing narrows the list to the ones that
contain the text, `Ctrl+Del` removes the selected one, a click takes one.
Destinations share one list, `F7` has its own, the other names share one.

Every prompt can be answered with the mouse: the `F5`–`F8` prompts have
OK and Cancel buttons, and each answer of a question is clickable.
`Left` / `Right` move the highlight between the answers, and `Enter`
takes the highlighted one.
Dropping files on a directory row of the other panel copies into that
directory; dropping anywhere else on that panel copies into the panel's
own directory.

## Panel tools

These launch other programs. The commands are in the config, so you can
point them at your own tools.

| What                                | Key               | Runs by default |
| ----------------------------------- | ----------------- | --------------- |
| View the file                       | `F3`              | `edx --viewer`  |
| Edit the file                       | `F4`              | `edx`           |
| Search below this directory         | `Ctrl+F` (panel)  | `searchx`       |
| Compare two files                   | `Shift+F2`        | `cpx`           |
| Compare and sync the two panel dirs | `Shift+F3`        | `syncx`         |
| Rename the marked entries at once   | `Ctrl+Space`, `R` | `mrx`           |

`Shift+F2` picks the pair itself: the two marked files, or the entry under the
cursor against the other panel's file with the same name.

`Shift+F3` opens syncx on the left and the right panel's directories, like
Total Commander's "Synchronize dirs". Both panels must be local directories.

`Ctrl+Space`, `R` opens mrx on the marked entries (or the one under the cursor), like
Total Commander's Multi-Rename Tool; the panel shows the new names when it
closes.

A search fills the panel with its hits ("panelized"). Then:

| What                                  | Key           |
| ------------------------------------- | ------------- |
| Go to the hit's real directory        | `Enter`       |
| Send the other panel there and follow | `Shift+Enter` |
| Leave the results                     | `Left`        |

## Remote panels and archives

| What                                        | Key                                                               |
| ------------------------------------------- | ----------------------------------------------------------------- |
| Connect the left / right panel (ssh or FTP) | `Ctrl+F1` / `Ctrl+F2`                                             |
| Disconnect it                               | `Ctrl+Alt+F1` / `Ctrl+Alt+F2`, or `Alt+Shift+F1` / `Alt+Shift+F2` |
| Enter an archive like a directory           | `Right`, `Enter`                                                  |
| Leave it                                    | `Left`, `Backspace`                                               |

The connect box is a field: type a host, or pick one from the list under
it. The ssh hosts come from `~/.ssh/config` — names only, so ssh still
handles users, ports, keys and jump hosts — plus the hosts you connected
to before. ssh takes the screen only when it has to ask something.

FTP servers are listed in the same picker as `ftp:<name>`. They come from
`ftp.servers` in `config.yml`; a key a server leaves out comes from
`ftp.server_defaults`. `host` may also be a full address, as Total
Commander shows it (`ftps://host:2121`):

```yaml
{
  ftp: {
    servers: [
      { name: nas, host: 192.168.1.20, user: me, },
      { name: site, host: ftp.example.com, user: deploy, tls_bool: 1, auto_resume_bool: 0, },
    ],
  },
}
```

- **Password:** put it in the entry as `password`, or leave it out and ccx
  asks. After a typed password works, ccx offers to remember it, encrypted,
  in `~/.ssh/ccx-ftp/` (Enter is yes). User `anonymous` is never asked.
- **Resume:** a shorter file of the same name at the destination is
  continued, not replaced (`auto_resume_bool: 1`, the default). With `0`,
  the overwrite question offers `r` resume and `R` resume all.
- **Lost connection:** ccx reconnects and goes on from the byte it reached.
  `timeout_seconds`, `connect_retries` (commands), `file_retries`
  (transfers) and `retry_delay_seconds` are set per server.
- FTP works on Windows too; the ssh panels do not.

**The console always stays local.** It never `cd`s to a remote path and
never runs a command on the far side. That is on purpose, not a gap. If you
want a remote shell, type `ssh host` in the console.

An archive is browsed as if it were a directory, so **extracting is just
`F5` out of it** — with the same questions and the same progress box. There
is no separate extract command.

## The console

| What                                        | Key                              |
| ------------------------------------------- | -------------------------------- |
| Run the typed line, full-screen             | `Enter`                          |
| Pull ccx back over a running command        | `Ctrl+O`                         |
| Show the shell's history as a list          | `Ctrl+Up`                        |
| Undo / redo on the command line             | `Ctrl+Z` / `Ctrl+Shift+Z`        |
| Give the screen back to the command         | `Ctrl+Backspace`                 |
| Type into the shell while a panel has focus | any printable key                |
| Scroll back one line                        | `PgUp` / `PgDn`                  |
| Scroll back half a pane                     | `Ctrl+PgUp` / `Ctrl+PgDn`        |
| Scroll back three lines                     | mouse wheel                      |
| Find text in the console                    | `Ctrl+F`                         |
| Insert the entry's name                     | `Ctrl+Alt+F`, `Ctrl+Enter`       |
| Insert its full path                        | `Ctrl+Alt+P`, `Ctrl+Shift+Enter` |
| Insert the panel's directory                | `Ctrl+Alt+D`                     |

`Enter` hands the whole terminal to the shell for as long as the command
runs, then takes it back. The command's output lands in normal scrollback,
so `Ctrl+Up` recalls the command afterwards like any other.

`Ctrl+Up` at the prompt shows the shell's history as a list above the
command line, newest at the bottom; on a typed line `Up` does it too. Only
entries that contain what you have typed are shown, and typing narrows the
list further. `Up`/`Down` walk it,
`PgUp`/`PgDn` move a page, `Enter` runs the selected entry, `Ctrl+Enter`
puts it on the command line to edit, `Del` deletes it from the history,
`Esc` closes the list. The list is ccx's own
history file, `~/.local/share/ccx/ccx-history.txt`, shared by every ccx you
run: a command run in one terminal is in the next history list of all the
others. The first run fills it from `~/.bash_history`; a command that starts
with a space is not kept. Each line in the file starts with the time the
command ran, `[2026-10-15 13:45:12]: `. The list marks the oldest row of
each hour and of each day with its own colour, and on a list at least
`console_history_stamp_min_width` columns wide (50) that row shows its time
(`13:45:12`) or date (`2026-10-15`) on the right. A line from an older file
has no time and counts as `2026-10-15 00:00:00`. Without ccx's bash
integration (another shell, no prompt marks) `Ctrl+Up` is the shell's own
Up.

With `console_history_auto_bool` set to `1`, the list also opens by itself
when you start typing on an empty command line. Then `Enter` runs what you
typed, as usual; it takes an entry from the list only after you have moved
the selection with `Up`/`Down`.

The list finds the same as the jump in a panel: entries that start
with what you typed, contain it, or have its letters in order with gaps.
The stripe on the left has the same colours, and the matched letters are
underlined. The newest entry of the best colour is selected first. With a
`*` there is no match with gaps.

A `*` on the line stands for any text in the search: `e*ho` finds `echo`.
It is shown purple, and still runs as a normal `*` (`ls *.py` works). Type
`\*` to search for a real star.

`Tab` on a typed line completes the file name under the cursor — ccx does it,
bash never sees the key. Names match as in the history list, with the same
stripe and underlined letters, and the best matches are on top. A `*`
stands for any text: with `report_q1_final`, `report_q2_final` and
`report_q3_draft` in the folder, `rep*fin` + `Tab` leaves only the two
`final` ones. If only one name matches, or only one starts with the word,
it replaces the word at once. Otherwise several matches open a second
list, on a blue plate, next to the word; typing narrows it, `Up`/`Down` walk
it, `Enter` or `Tab` puts the selected name in place of the word, `Esc`
closes it. Only one of the two
lists is open at a time. On an empty line `Tab` switches to the other panel and focuses it.

On the first word of a command — or after `|`, `;`, `&&`, `sudo` — `Tab`
lists command names instead: aliases, functions, builtins, programs on
your `PATH`, and the files and folders here. Each kind has its own
colour: aliases orange, functions violet, builtins yellow, programs and
folders in the panel's own colours, files in the list's plain colour. Functions starting with `_` show only when
you type the `_`. This needs bash with ccx's shell integration;
elsewhere `Tab` lists file names.

In a git repo, `Tab` also lists the branches that match the word, wherever it
stands on the line: local ones green, remote ones red. `fea` + `Tab` finds
`feature/login`. While a branch matches, a file or a command is not put in
at once; the list opens. With nothing typed yet, the branches show only after
a git command. After `checkout` and `switch`, a branch that exists only on
the remote is also listed without the remote's name (`x` for `origin/x`), so
git makes the local branch for it.

`Ctrl+F` in the console opens a find box on its bottom row. Every match in
the console and its scrollback lights up; case does not matter. Each key you
type flashes the matches yellow, then they fade to blue. The current match
is orange, and the box shows which one it is (`2/11`, counted from the
newest). `Enter` or `F3` go to the next older match, `Shift+Enter` or
`Shift+F3` to the next newer one; the console scrolls to it. `Esc` closes
the box, and the matches go with it. In a panel, `Ctrl+F` is still the
`searchx` tool.

Past find texts are kept, as in edx. A list above the box shows the ones
that contain what you typed, newest at the bottom. `Up`/`Down` walk it,
`Ctrl+Enter` puts the selected text in the box, and so does `Enter` after
you walked the list; `Del` then deletes it from the history. The next
`Ctrl+F` starts with the last text, selected.

## Selection and clipboard

| What                                       | Key                                         |
| ------------------------------------------ | ------------------------------------------- |
| Select in the console, by character / word | `Shift+Left/Right`, `Ctrl+Shift+Left/Right` |
| Select across output and scrollback        | drag with the mouse                         |
| To line start / end                        | `Shift+Home` / `Shift+End`                  |
| Select the command line; again: everything | `Ctrl+A`, then `Ctrl+A` again               |
| Copy                                       | `Ctrl+C`, `Ctrl+Ins`                        |
| Cut                                        | `Ctrl+X`, `Shift+Del`                       |
| Paste                                      | `Ctrl+V`, `Shift+Ins`                       |
| Drop the selection                         | `Esc`                                       |
| Select with the mouse                      | drag                                        |
| Right-click                                | copy with a selection, paste without one    |
| Copy marked paths / names from a panel     | `Ctrl+C` / `Ctrl+Alt+C`                     |
| Cut them, so a paste moves                 | `Ctrl+X`                                    |
| Paste into this panel's directory          | `Ctrl+V`                                    |
| Copy names / paths, with details too       | `Ctrl+Space`, then `N` `P` `D` `F`          |

A selection lights up its other occurrences in the console. Green is the
same case, olive another case; the brighter plate is a whole word, the
darker one part of a longer word. The colours are `echo`,
`echo_othercase`, `echo_part` and `echo_othercase_part` in `colors`.

The copy rows of the files menu take the marked entries (or the one under the
cursor) as text, in the panel's order: names, full paths, names with details,
or full paths with details. Details are size, date, permissions and
owner:group, in aligned columns; sizes are right-aligned with grouped digits,
as in the panel.

`Keys for a terminal…` in the view menu lists the sets of keys (`x`, `wt`,
`terminator`, `kitty`), marks the one saved and the one in use, and switches
to the one you pick at once.

`ccx as root (sudo)…` starts a second ccx as root, in the panel's
folder. sudo asks for your password. This ccx is red, and so are the
tools you start from it. Quit it to come back to your own ccx.

`Idle periods…` lists when you were away in the last 48 hours, newest
first: start, end and length on each row. `idle_minutes` (default 5) with
no key and no mouse click, drag or wheel in any ccx is an idle period.
Plain mouse moves are not seen. Time with no ccx running never counts.
Time in another window counts as idle; with `idle_count_unfocused_bool`
`0`, losing focus ends a period instead. Time while the machine slept is
a period of its own, marked `sleep`. Every ccx writes its events to
`<config>/wxl/idle/`, so the list survives a restart and is the same in
every ccx.

`Make executable` gives the marked files (or the one under the cursor)
execute permission for everyone who may read them: `0640` becomes
`0750`. Folders are skipped. Not on Windows, where the extension decides.

`Add permissions…` and `Remove permissions…` open a box of rwx
ticks for owner, group and others. Space ticks, Enter runs, Esc closes.
They act on the marked entries, or the one under the cursor.
`Recursive` is ticked each time the box opens: the change then reaches
everything inside a folder too. A symlink inside a folder is not
followed. Exec changes files only: a folder keeps its x, which
means "may enter". Not on Windows.

`Set the owner…` changes the owner of the marked entries, or the one
under the cursor, and of everything inside a folder. It asks for the user
and offers your own name; you can type another name or a user number. The
group stays. A symlink changes itself, not the file it points at. Files of
another user need root: ccx tries as you first, then asks, and `U` (sudo
all) does the rest as root. Local disk only, not on Windows.

`Set the group…` does the same for the group, and the owner stays. It
offers your own main group. Without root you can only set a group you are
in, and only on your own files.

`Create symlink…` makes a symlink in the other panel's folder, to the
marked entry or the one under the cursor. It asks for the link's name and
offers the entry's own. Several marked entries keep their names; ccx only
asks yes or no. Local disk only. It is the same as `Ctrl+Alt+Shift+F5`.

`User commands…` lists your own commands from `user_menu.items` in the
config. ccx ships none. Each one runs on the marked entries, or on the
entry under the cursor; `{paths}` in the command becomes all of them,
each quoted. `{other_paths}` is the same from the other panel. The marks
stay.

`user_args` lists values to ask for before the run, one box each, in
order. The command reads them as `{user_arg1}`, `{user_arg2}`, …, each
quoted as one word. An entry is a label, or `{ label: …, default: … }`
to prefill its box. Esc or an empty box cancels the run.

```yaml
user_menu: {
    items: [
        { label: Join text files, user_args: [Output file],
          command: "cat {paths} > {user_arg1}", },
        { label: Join MP3 files,
          user_args: [{ label: Output file, default: joined.mp3 }],
          command: "mp3join {user_arg1} {paths}", },
    ],
},
```

`launch` is `console` (default: typed into the shell, the output stays in
the console) or `fullscreen`. Not on a remote panel or in an archive.
`{other_paths}` and `user_args` work in `panel_tools` commands too.

---

# Settings

Config file: `~/.config/ccx/config.yml`.
It starts as `{}` and ccx never writes it again. Next to it:

- `win-term-config.yml`, `x-config.yml`, `terminator-config.yml` and
  `kitty-config.yml` — every setting with its shipped value, one file
  per set of defaults. Rewritten on each start, so they are never out of
  date. Copy the lines you want from the file for your terminal.
- `themes/<name>.yml` — your own color themes. `themes/example-light.yml`
  is written on every start: copy it to start your own. A theme only
  changes colours; what it leaves out stays as in `dark`.

Settings for every WXL app at once go in `~/.config/wxl/config.yml`.
It sits under each app's own `config.yml`: a key there applies to every
WXL app, and an app's own file still wins for that app. Beside it,
`example-config.yml` lists the settings all the apps share, with a
comment on each key: the machine's name and tint (`machine`), the typing
flash (`type_flash`) and the key demo (`demo_keys`). It is rewritten on
every start and never read, so copy the lines you want into
`wxl/config.yml`:

```yaml
{
    # a slower, orange typing flash, in every app
    type_flash: { color: "#ffaf00", fade_seconds: 2.0, },
}
```

To tell your machines apart, give each one a tint in its `wxl/config.yml`.
Every WXL app then mixes it into its plain backgrounds. Cursors,
selections and status rows keep their colours.

```yaml
{
    machine: {
        name: "",       # empty: the hostname
        tint: {
            enabled_bool: 1,        # it ships as 0: no tint
            # one of: horizontal | vertical | tlbr | trbl
            direction: tlbr,
            start: { color: "#ff4040", strength: 0.25, },
            end: { color: "#4060ff", strength: 0.10, },
        },
    },
}
```

- `direction` goes from `start` to `end`: left to right, top to bottom,
  top left to bottom right (`tlbr`), top right to bottom left (`trbl`).
- `strength` is how much of the color is mixed in, from 0 (none) to 1.
- The same `start` and `end` give one flat tint.

A WXL app that runs as root is red instead. The `sudo` block sets that
tint, with the same keys as `machine`; `sudo: { tint: { enabled_bool: 0, }, }`
turns it off. With `sudo`, the apps use your config files, not root's.

If ccx cannot use your `config.yml` (broken YAML, a bad value, an unknown
key), it starts on the shipped defaults and shows what was wrong in a box
over the first screen. Press `Enter` to close it.

The file is YAML. `#` starts a comment, and most values need no quotes:

```yaml
{
    # small screen
    layout: { panel_height_percent: 18, },
}
```

A value with `#`, `:`, `,` or brackets in it needs quotes (`"#202020"`).

Some settings worth knowing:

| Setting                                 | Default                   | What it does                                                                                |
| --------------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------- |
| `show_hidden_bool`                      | `1`                       | show dotfiles                                                                               |
| `git_status_bool`                       | `1`                       | in a git repo, show each entry's git status and the repo's line; colour the repo folders    |
| `git_line_bool`                         | `1`                       | `0` = no repo line over the listing, only the letters                                       |
| `theme`                                 | `dark`                    | `dark`, `light`, or a file in `themes/`                                                     |
| `splash_bool`                           | `1`                       | the startup animation                                                                       |
| `left_start_cwd`, `right_start_cwd`     | `auto`                    | where each panel opens, see below                                                           |
| `sort_order`                            | `name`                    | `name`, `ext`, `size`, `mtime`                                                              |
| `panel_typing`                          | `console`                 | plain typing in a panel goes to the shell; `jump` makes it jump to a name                   |
| `jump_match`                            | all three                 | what a jump, the history and `Tab` find: `prefix`, `substring`, `fuzzy`; `[]` = all         |
| `jump_fuzzy_min`                        | `3`                       | fuzzy matching starts at this many typed letters                                            |
| `layout.chrome`                         | `minimal`                 | `full` draws a full box around each panel                                                   |
| `layout.panel_height_percent`           | `25`                      | how much of the screen the panels take                                                      |
| `console_dim_amount`                    | `0.4`                     | how far the console fades while a panel has focus; `0.0` = off                              |
| `console_scroll_lines`                  | `1`                       | lines per `PgUp` press                                                                      |
| `console_history_rows`                  | `12`                      | most entries the history list shows at once                                                 |
| `console_history_max_entries`           | `10000`                   | most commands ccx's history file keeps                                                      |
| `console_history_store_duplicates_bool` | `0`                       | `1` = keep every run of a command, each with its own time; `0` = each command once          |
| `console_history_stamp_min_width`       | `50`                      | list width from which the history list's hour and day rows show their time or date          |
| `console_history_auto_bool`             | `0`                       | `1` = typing on an empty command line opens the history list; `0` = only `Ctrl+Up` opens it |
| `console_complete_rows`                 | `12`                      | most names the `Tab` file-name list shows at once                                           |
| `console_find_flash_hold_seconds`       | `0.08`                    | how long `Ctrl+F`'s matches stay fully lit after each key                                   |
| `console_find_flash_fade_seconds`       | `0.6`                     | how long they then take to fade to the match colour                                         |
| `console_find_history_size`             | `20`                      | how many past find texts are kept                                                           |
| `prompt_history_size`                   | `20`                      | how many past answers each prompt list keeps                                                |
| `prompt_history_rows`                   | `8`                       | how many past answers a prompt list shows at once; the list scrolls                         |
| `panel_denied_flash_hold_seconds`       | `0.15`                    | how long a panel stays fully red after `Enter` on a folder ccx cannot read                  |
| `panel_denied_flash_fade_seconds`       | `0.5`                     | how long the red then takes to fade                                                         |
| `sound_bool`                            | `1`                       | `0` = no sound when a folder cannot be entered                                              |
| `sound_denied`                          | `Windows Exclamation.wav` | the sound then; a bare name is in Windows' `Media` folder                                   |
| `console_follow_focus_bool`             | `1`                       | the shell follows the focused panel                                                         |
| `swap_escape`                           | `ctrl+o`                  | key that pulls ccx back over a running command; empty turns it off                          |
| `clock_time_format`                     | `HH:MM:SS`                | left panel's clock; empty turns it off                                                      |
| `clock_date_format`                     | `YYYY-MM-DD`              | right panel's clock; empty turns it off                                                     |
| `machine_badge_seconds`                 | `2`                       | how long the machine's name shows in the date's place; `0` = never                          |
| `machine_date_seconds`                  | `0.5`                     | how long the date then shows; `0` = only the name                                           |
| `panel_tools`                           | see above                 | what Shift+F2 / F3 / F4 / Ctrl+F run                                                        |
| `user_menu`                             | empty                     | your own commands (`Ctrl+Space`, `U`)                                                       |
| `idle_minutes`                          | `5`                       | minutes with no key or mouse input that make an idle period (`Ctrl+Alt+Space`, `I`)         |
| `idle_count_unfocused_bool`             | `1`                       | time in another window counts as idle; `0` = losing focus ends a period                     |

`left_start_cwd` / `right_start_cwd`: `auto` opens the last session's
directory when the shell started ccx by itself, and the current directory
when you typed `ccx`. The other values are `cwd`, `home` and `last_state`.

Panel heights, sort order and a few other choices you change at runtime are
saved to `state.yml` the moment you change them, and win over the config
file next time.

# Command line

```sh
ccx                     # normal start
ccx --cwd DIR           # start both panels here
ccx --theme light       # a theme for this run
ccx --config PATH       # read this config file too
ccx --no-config         # shipped defaults only
ccx --defaults x        # a set of defaults, for this run
ccx --no-splash
ccx --console-shell zsh # another shell in the console
ccx --demo-keys         # show each key and mouse click, for recordings
ccx --trace-input       # log the keys and what goes to the shell
ccx --keys              # report every binding
ccx --cheatsheet        # the F1 sheet as plain text
ccx --version           # the commit this build came from
```

Stuck in Vim reading this? Don't panic: close the terminal, or restart the PC if you must.
See you next time in CCX/EDX.

