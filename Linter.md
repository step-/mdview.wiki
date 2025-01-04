# Linter

The `--lint` command-line option enables a simple internal linter.

The linter can report auto-heading links that have identical [anchors], a sign of potential heading-text [collisions].
The report is shown at the top of the page, if auto-heading links and the [Table of Contents] (ToC) are enabled.
The report is limited to heading levels up to the selected ToC level. Nothing is reported if all anchors are different.

[anchors]: <http://github.com/step-/mdview/wiki/Extensions#auto-heading-link-anchors>
[collisions]: <http://github.com/step-/mdview/wiki/Extensions#limitations>
[Table of Contents]: <http://github.com/step-/mdview/wiki/Extensions#table-of-contents>
