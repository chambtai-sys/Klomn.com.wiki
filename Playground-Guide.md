# Playground Guide

Open the playground: https://chambtai-sys.github.io/Klomn.com/

## Editor & presets

Pick an example from the dropdown — Basics, Fibonacci, Closures, Lists & comprehensions, Primes (sieve), Dicts & data, Classes, f-strings & formatting, try / except — then press **▶ Run** (or Ctrl+Enter). Tab indents. The editor shows line numbers and a live line count.

## Inspector tabs

After each run, the inspector shows:

- **Output** — everything the program printed, plus friendly errors with a caret pointing at the offending line.
- **Variables** — the globals left behind by the run, with their types and values.
- **AST** — the parsed syntax tree.
- **Tokens** — the lexer's token stream, with positions.
- **REPL** — an interactive session (below).

## REPL

State persists between lines:

```
>>> x = 41
>>> x + 1
42
```

End a line with `:` to start a block; a blank line runs it. **Reset** clears the session. The REPL has its own state, separate from editor runs.

## Sharing & files

- **🔗 Share** copies a link with your code encoded in the URL hash — no server stores anything.
- **⬇ .py** downloads the editor contents; **📂 Load** opens a local `.py` file.

## Theme

The ☀️/🌙 button toggles light and dark themes; your choice is remembered in `localStorage`.

See also: [[Getting Started]] · [[FAQ]]