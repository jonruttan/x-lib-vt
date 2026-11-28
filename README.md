# x-lib-vt

A terminal screen emulator for [x-lang](https://github.com/jonruttan/x-lang),
written in x and compiled: the bytes a program writes, read as a terminal
reads them into a grid of cells and styles, and the rows that changed
written back out at a place on the terminal. tmux 3.8 is what it is tested
against. It was x-tmux's screen engine; x-tmux and x-term use it.

x-lib-vt holds the bundle `vt`. It is a library: it has modules and no
entry, so there is nothing to start with `x -l`. A program imports what it
uses.

```x
(import vt/vt vt-make vt-feed! vt-render! vt-out vt-origin!)
(def h (vt-make 24 80))
(vt-origin! h 1 0)              ; drawn from the terminal's second row
(vt-feed! h ptr len)            ; LEN bytes at PTR, as a program wrote them
(vt-render! h)                  ; the byte count written at (vt-out h)
```

## Modules

| Module | |
|---|---|
| `vt/vt` | the screen and the reference engine: cells, attributes and styles, the alternate screen, scrollback, UTF-8 and wide characters, and the render |
| `vt/jit` | the same feed and render compiled by x-lang's assembler lane, proved against `vt/vt` and adopted |
| `vt/width` | how many cells a character takes, as tmux 3.8 counts them |

## The screen

`(vt-make ROWS COLS)` makes a screen that keeps 2000 rows of history;
`(vt-make-history ROWS COLS LIMIT)` keeps `LIMIT`. A screen is
`(KEEP . S)`: `S` points at its state words, `KEEP` holds its buffers.

`(vt-feed! H PTR LEN)` reads `LEN` bytes at `PTR`. A read may end in the
middle of an escape sequence or a UTF-8 character; the next read carries
on from there. `(vt-render! H)` writes the rows marked since the last
render, at `(vt-out H)`, and answers the byte count. `(vt-origin! H ROW
COL)` sets where the render puts the screen's top-left cell, and
`(vt-touch! H)` marks every row, so the next render writes the whole screen.

What a screen holds can be read back: `(vt-row H R)` is row `R`'s text,
`(vt-cursor H)` is `(ROW . COL)`, `(vt-size H)` is `(ROWS . COLS)`,
`(vt-history H)` is the count of history rows and `(vt-history-row H I)`
one of them. `(vt-carry H ROWS COLS)` makes a screen of a new size with
`H`'s cells where they fit.

The modes a program sets are answered for the host to act on:
`(vt-cursor-shown? H)` (?25), `(vt-cursor-keys? H)` (?1, cursor keys as
SS3), `(vt-bracketed? H)` (?2004).

## The compiled engine

`(vt-jit!)` builds the compiled feed and render, proves them against
`vt/vt` on an exercise of every sequence the screen reads, and makes them
the engine `vt-feed!` and `vt-render!` use. It answers `#f` and leaves the
reference engine in place on a host with no JIT, or one whose word is not
8 bytes. The machine code is kept by x-lang's `jit-group` under the key
`x-lib-vt-N`: a later process pours it and skips the proof. Any change to
the compiled forms bumps `N`.

## Tests

    make test     the suite
    make check    the suite against tests/contract/known-failures.txt

`tests/specs/screen.spec.md` holds what a tmux 3.8 pane shows for each
case's bytes; `compiled.spec.md` feeds exercises through both engines and
compares them after every read; `lookups.spec.md` fails on a primitive, a
type or a libc function looked up inside a call.

## Install

It needs x-lang at the release `bundle.xon` declares.

    make install    copies the bundle to <share>/bundles/vt

## Licence

MIT No Attribution (MIT-0).
