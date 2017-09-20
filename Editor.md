# Notes for a Timeless editor

A list of some useful features of a Timeless mode in Emacs, or another editor for Timeless code.

- Define _bound name_ as one that is restricted by assertions, and _free name_ as one that is unrestricted. Accidental use of a bound name, when a free name is intended, can be avoided if names bound outside a comprehension are highlighted within a comprehension.

- A fixed-width ligature font such as https://github.com/tonsky/FiraCode would be useful, so that the arrows `->`, `-->`, and `~>` appear as single glyphs.

- A key binding could be defined that transforms the next keystrokes to the equivalent non-ASCII Timeless character. For example, `C-q` in Emacs could be extended to do this.

- Auto-indent could attempt to vertically align related arrows and vertical bars.

