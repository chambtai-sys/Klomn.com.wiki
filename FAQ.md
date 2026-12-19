# FAQ

## Is this real Python?

No — and it doesn't pretend to be. Klomn is a **Python-flavoured subset** with its own lexer, parser and tree-walking interpreter, written in JavaScript. It covers functions and closures, classes with inheritance and `super()`, dicts/tuples/sets, slicing, comprehensions, f-strings, `try`/`except`, `import math` and a seedable `import random`.

Honest limits: there is no file or network I/O, no third-party packages, and some CPython corners (generators with `yield`, decorators with arguments, metaclasses…) are out of scope. If you need full Python in the browser, use Pyodide; if you want to see how a language works under the hood — tokens, AST, variables — that's what Klomn is for.

## Where does my code go?

Nowhere. Everything runs locally in your browser; share links encode the code in the URL itself. There is no server and no tracking.

## What if my program loops forever?

A step limit stops runaway programs with a friendly error instead of freezing the tab.

## Why is the site not at klomn.com?

The original klomn.com domain is currently down. The playground is hosted on GitHub Pages: https://chambtai-sys.github.io/Klomn.com/

## Who made this?

Klomn was originally built with **Jules** (Google's coding agent). The 2.0 engine and this playground were revived by **PawOps** 🐾 as part of **Project P.J — Peace, Jules 🖐😌**. MIT licensed.

## Where's the language itself?

The engine lives at https://github.com/chambtai-sys/Klomn and is vendored into this repo under `vendor/klomn/` so the playground stays zero-dependency and works offline.

See also: [[Home]] · [[Getting Started]] · [[Playground Guide]]