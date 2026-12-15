# mrx

Rename many files at once, like Total Commander's Multi-Rename Tool. A WXL
app ("Multi-Rename eXperience").

```
mrx FILE...
mrx --list FILE        # the paths in FILE, one per line
```

From ccx: mark the files and press `Ctrl+M`. Ctrl+M needs a terminal with
the kitty or win32 key protocol (kitty, Windows Terminal); in Terminator
it is `Alt+M`. When mrx closes, ccx shows the new names.

## The dialog

```
┌ Multi-Rename — 4 items ──────────────────────────────────────────────────X
│ Rename mask: file name    Extension     Search & Replace                 │
│ holiday_[C:3]             [E]           Search for:   IMG_               │
│ [N] [N#-#] [C] [P] [YMD]  [E] [E#-#]    Replace with:                    │
│                           Case [ ]   Once [ ]   Ext too [ ]   RegEx [ ]  │
│ Upper/lowercase           Define counter [C]                             │
│ ‹ lowercase            ›  Start at 1        Step by 1      Digits 1      │
├ Old name ─────────────┬ New name ─────────────┬ Size ───┬ Date ──────────┤
│IMG_0001.JPG           │holiday_001.jpg        │   3.1 MB│2026-08-01 10:22│
│IMG_0002.JPG           │holiday_002.jpg        │   3.1 MB│2026-08-01 10:22│
├──────────────────────────────────────────────────────────────────────────┤
│  Enter Start!    Alt+U Undo    Esc Close                     4 to rename │
└──────────────────────────────────────────────────────────────────────────┘
```

- **Rename mask** builds the new name, **Extension** the new extension.
  Both take text and placeholders.
- **Search & Replace** runs on the result, then **Upper/lowercase**.
  Left / Right steps the case setting; `F4` or a click opens its list.
- The list shows every new name as you type: green when it changes,
  grey when not, red when it cannot be used (the status row says why).
- **Start!** (Enter) renames. It refuses while any row is red.
- **Undo** (Alt+U) puts the last rename back — also after mrx was
  closed.
- **Close** (Esc, Ctrl+Q).

`Tab` walks the fields, the rows of boxes and the rows of buttons; inside
a row, Left / Right moves and Space ticks a box. The mouse clicks them
all. A field reached by Tab has its text selected: typing replaces it.
`F1` shows every key; `mrx --cheatsheet` prints the same list.

## Placeholders

| Placeholder                               | Gives                                                       |
| ----------------------------------------- | ----------------------------------------------------------- |
| `[N]`                                     | the old name, without the extension                         |
| `[N5]`, `[N2-5]`, `[N2-]`                 | character 5, characters 2 to 5, 2 to the end                |
| `[N2,3]`                                  | 3 characters from the 2nd                                   |
| `[N-3-]`                                  | the last 3 characters (negative: from the end)              |
| `[E]`, `[E1-2]`                           | the extension, or part of it                                |
| `[C]`                                     | the counter (start, step, digits below)                     |
| `[C10+5:3]`                               | a counter with its own start, step and digits               |
| `[P]`, `[G]`                              | the parent / grandparent folder's name                      |
| `[YMD]`, `[hms]`                          | the file's date and time                                    |
| `[Y]` `[y]` `[M]` `[D]` `[h]` `[m]` `[s]` | one part of the date or time                                |
| `[U]` `[L]` `[F]` `[n]`                   | upper / lower / First Letters / as it was, for what follows |
| `[[`, `]]`                                | a bracket                                                   |

The buttons under the masks insert them; `[N#-#]` (Alt+R) lets you pick
the characters of the current row's name with Shift+arrows.

## Search & Replace

- `a|b` with `x|y` replaces `a` by `x` and `b` by `y`.
- **Case**: case-sensitive. **Once**: only the first match. **Ext too**:
  the extension too. **RegEx**: a regular expression; `$1` in the
  replacement is the first group.

## Safe renaming

- Two files that would get the same name, or a name that is taken, are
  red, and nothing is renamed.
- Swaps work: `a` → `b` and `b` → `a` in one go.
- An existing file is never overwritten.

## Config

`config.yml` in mrx's config folder; `example-config.yml` beside it shows
every setting. `start` holds what the dialog opens with the first time:
the masks, the search, the boxes, the case setting and the counter. After
that mrx opens with the values you used last.
