# Changes since version 2024.12.14

### New features

* [Saving the Table of Contents]

  Automatically save the Markdown text of the Table of Contents to the [Backing file].

* [Simple linter]

  The `--lint` command-line option enables a simple internal linter capable of reporting when two auto-heading links have identical anchors, a sign of potential heading-text collisions.

### Changes to existing features

* None.

### Fixed

* Null pointer accessing an invalid resource URI from the command line (introduced in 2024.12.14).

* A markdown table starting on line 1 is not recognized, and processed as a paragraph.

* A potential Pango markup error when pressing `[F1]`, if the `--unsafe-html` option is enabled.

### Other

* Added a test suite.

* Updated AI-generated French translation.

* Updated copyright notices.

### Links

[Commit log](<https://github.com/step-/mdview/compare/2024.12.14...2025.01.04>)

[Saving the Table of Contents]: <http://github.com/step-/mdview/wiki/Extensions#table-of-contents>
[Backing file]: <http://github.com/step-/mdview/wiki/Viewer#the-backing-file>
[Simple linter]: <http://github.com/step-/mdview/wiki/Linter>
