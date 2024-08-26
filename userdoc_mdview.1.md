**USAGE**
```
mdview [OPTIONS] PATH [HOMEPAGE [TITLE]]

PATH is the file or directory to open. HOMEPAGE is the default file to open
if PATH is a directory. If HOMEPAGE is empty "index.md" is opened.
Relative paths in markdown begin at directory PATH, and if not found,
at the folder of the currently viewed file.
If TITLE is empty "mdview" is used for the window title.

```
**OUTPUT FORMATS**
```
If an output format is not specified the file is opened in the GUI viewer.
Some formats can be tweaked (see section OUTPUT FORMAT TWEAKS).

 --ansi          text with ANSI escape codes
 --html          HTML fragment
 --text          plain text
 --tty           text with vt100 codes

```
**OUTPUT FORMAT TWEAKS**
```
 --cm-block-end  add an empty line at code block end
 --html5         output HTML5 rather than XHTML
 --soft-break    start a new line at each soft break, a line ending inside a
                 markdown paragraph, instead of joining lines with a space
 --unsafe-html   include raw HTML in HTML output fragment

```
**EXTENSIONS**
```
Options that start with "--no" are enabled by default.

 --auto-lang     prefer opening File.$LANG.ext over File.ext
                 auto-language is only supported for the GUI viewer
 --no-auto-code  disable rendering certain plain words as code spans
 --no-extensions disable all extensions
 --no-permlink   disable permissive auto-links (linkifying unmarked links)
 --no-shebang    disable shebang detection
 --no-smart      disable smart text replacement
                 smart text works better without --soft-breaks
 --no-table      disable support for markdown tables

```
**MISCELLANEOUS**
```
 --version       print version and license information and exit

```
**DEPRECATED**
```
These options could go away at the next release -- use substitutes from above

 --no-ext        DEPRECATED, like --no-auto-code, --no-permlink, --no-shebang
                 and --no-table all combined

```
