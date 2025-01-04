```
USAGE
    mdview [OPTIONS] HOMEPATH [HOMEPAGE [TITLE]]

Press [F1] in the GUI viewer to open the Welcome Page and get more help.
HOMEPATH is the file or directory to open. HOMEPAGE is the file to open if
HOMEPATH is a directory. If HOMEPAGE is empty, "index.md" is used instead.
If TITLE is empty, "mdview" is used for the window title.
In Markdown, relative paths are based on the directory of the currently viewed
file. If this fails, the directory of the HOMEPAGE file is used.

OUTPUT FORMATS
If an output format is not specified the file is opened in the GUI viewer.
Some formats can be tweaked (see section OUTPUT MODIFIERS).

--ansi             Text with ANSI escape codes.
--html             HTML fragment.
--text             Plain text.
--tty              Text with vt100 codes.

OUTPUT MODIFIERS
--cm-block-end     Add an empty line at code block end.
--html-base=[PATH] Use PATH instead of HOMEPATH for the <base> tag. An
                   empty PATH leaves out the <base> tag and javascript.
--html-css=N       Embed CSS style sheet N, N in 0..2 (default 2 for the HTML
                   preview in the Viewer, 0 otherwise). Implies --html-full.
--html-full        Generate a full HTML document, with a <base> tag that sets
                   relative links to HOMEPATH, and javascript to assist
                   internal link navigation. See also the --html-base option.
--html5            Output HTML5 rather than XHTML.
--output=FILE      Redirect output to file FILE.
--soft-break       Instead of joining lines with a space, start a new line at
                   each soft break (line ending inside a Markdown paragraph).
                   Soft breaks can inhibit some smart text replacements.
--soft-break-br    Append a hard break after a soft break in HTML output.
--unsafe-html      Include raw HTML in all output formats.

EXTENSIONS
--auto-lang        If a link targets "File.ext", and "File.$LANG.ext" exists,
                   open the latter. This feature allows automatic linking to
                   translations and is only available for the Viewer.
--no-auto-code     Disable rendering certain plain words as code spans.
--no-extensions    Disable all extensions.
--no-heading-link  Do not add heading anchors. This feature is only available
                   for the Viewer and HTML output.
--no-permlink      Disable permissive auto-links (linkifying unmarked links).
--no-shebang       Disable file shebang detection.
--no-smart         Disable smart text replacements.
--no-strikethrough Disable support for striking text.
--no-table         Disable support for Markdown tables.
--toc-level=LEVEL  Replace the Table of Contents for the first occurrence of
                   "<!--[toc]-->" in the document. If the pattern is not
                   found place the ToC at the top. This feature needs heading
                   link anchors, and either the Viewer or HTML output.

MISCELLANEOUS
--dump-css=N       Output CSS style-sheet N and exit.
--lint             Enable the linter.
--version          Print version and license information and exit.

ENVIRONMENT
Program options can also be set using the environment variable MDVIEW_OPTIONS.
A command-line option will override any option with the same name set through
this variable. However, if MDVIEW_OPTIONS specifies HOMEPATH, HOMEPAGE, or
TITLE, these values will take precedence over their command-line counterparts.
```
