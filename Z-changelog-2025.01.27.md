# Changes since version 2025.01.04

### New features

* Added a File Open dialog button to the tool bar, and the corresponding `Ctrl+O` hotkey.

* The [Linter] was extended to report headings whose Table of Contents links will not be clickable.

* New command-line options:

  * `--bare` output mode.  Think of `--text` but without the decorations.
    The "bare" mode removes most Markdown elements on output, leaving only the ruler, list indentation without bullets, and column alignment without vertical bars (columns are separated by two spaces).
    You can use `mdview --bare -h` to print the help page without color codes.

  * `--license` prints the program license.

### Changes to existing features

* Version and license information are now split between two options, and `--version` just prints the version number and nothing else.

* The contents of the [Backing file] are preserved if the Table of Contents is empty.

* Reloading a non-existent home page is prevented, and outputs an informational
  message to the status bar.

### Fixed

* In `--text` mode an image name was incorrectly wrapped with angular rather than curly brakets.

* The shell comment `# "A"` within a Markdown code block could be mistaken for
  a heading, and generate an entry in the Table of Contents.

* In some smart text replacements, double quotes could become single quotes.

* The parser could output a spurious U+F611 character.

* Interrupting the program with `Ctrl+C` did not remove the backing file from `/tmp`.

* Some memory leaks and invalid pointer access errors were fixed.

### Other

* The POT translation template, and the AI-generated French translation were updated.

### Build

* Make and meson can generate a manpage (`mdview.1`) if the help2man(1)
  command is installed.

* Fixed an issue with the meson build picking resources outside the build directory.

### Links

[Commit log](<https://github.com/step-/mdview/compare/2025.01.04...2025.01.27>)

[Saving the Table of Contents]: <http://github.com/step-/mdview/wiki/Extensions#table-of-contents>
[Backing file]: <http://github.com/step-/mdview/wiki/Viewer#the-backing-file>
[Linter]: <http://github.com/step-/mdview/wiki/Linter>
