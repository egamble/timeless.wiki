## Notes for a Timeless editor

Some useful features of an editor for Timeless code, such as a Timeless mode in Emacs.

- Accidental use of bound names can be avoided if free names are highlighted. Define the _container_ of an expression to be the comprehension that most proximally contains the expression. A name is defined to be _free_ if it doesn't appear outside its container, except in other comprehensions. Such free names could be highlighted. Names at top level that are not predefined could also be highlighted.

- A fixed-width ligature font such as https://github.com/tonsky/FiraCode would be useful, so that the arrows `->`, `=>`, and `~>` appear as single glyphs.

- A key binding could be defined that transforms the next keystrokes to the equivalent non-ASCII Timeless character. For example, `C-q` in Emacs could be extended to do this.

- Auto-indent could attempt to vertically align related arrows and vertical bars.

