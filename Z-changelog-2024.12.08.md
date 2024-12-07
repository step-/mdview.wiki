# Changes since version 2024.08.26

### New features

* Added internal Help and Welcome pages.

* New command-line options:
  - `--dump-styles`
  - `--html-base`
  - `--html-css=` 1(minimal style sheet) 2([github-markdown-css])
  - `--html-full`
  - `--no-strikethrough`
  - `--no-heading-link`
  - `--output=`
  - `--toc-level=` 1 -- 6

* Options can be passed via the `MDVIEW_OPTIONS` environment variable. Command-line options take precedence over `MDVIEW_OPTIONS`. However, if `MDVIEW_OPTIONS` sets values for `HOMEPATH`, `HOMEPAGE` and `TITLE` the values in `MDVIEW_OPTIONS` override the respective values on the command-line.

* The command-line and the Viewer support the following `HOMEPAGE` types:
  - Local file path
  - `search://` URI
  - `resource://` URI
     Resource URIs are used internally for the embedded welcome, usage and error pages. They can also be used to open files located in the `mdview` sub-directory under elements of the `$XDG_DATA_DIRS` and `$XDG_DATA_HOME` pathname arrays.

* Support image resources.
  Image format is auto-detected for all formats that gdk-pixbuf supports.
  Example: `![an image](resource:///image.png)`.

* Viewer: Add custom application icon.

* Viewer: change: no longer render markdown link titles as page content.

* Viewer and HTML output: Add Table of Contents (initially disabled). Enable it from the user interface or with option `--toc-level`.
  - Clicking a ToC entry jumps to the corresponding heading.
  - ToC placement -- The automatically-generated ToC replaces the first occurrence of the string `<!-- [toc] -->` in the markdown document.  If the string cannot be found, the ToC is placed at the top of the document.

* Viewer and HTML output: Auto-heading links add anchors (jump targets) to the headings, so it becomes possible to address a document section from an internal link, such as `[Chapter 1](#chapter-1)`. Three different anchor formats are supported, see [Extensions -- Auto-heading links].

* Display an error page (with back-link) when attempting to load a non-existent local file, a missing resource, or a failed file search. Within the error page, the `[C-e]` (edit) hotkey allows editing the failing source file.

* Viewer: Load pages asynchronously allowing to keep refreshing the main window. While a page is loading:
  - A progress bar is visible at the bottom of the window.
  - A "Cancel loading" button is available (hotkey `[C-x]`).
  - The top toolbar and some hotkeys are disabled.

* Viewer: Add ability to preview the page as an HTML file in the web browser:
  - Assigned hotkey: `[A-p]`.
  - Output `.md.html` file to the `/tmp` directory.
  - Internal links ending with `.md` are rewritten to end with `.md.html`.
  - Affected by `--html-base`, `html-css`, `--html-full`, `--output`.
  - Defaults to CCS style sheet 2 when only `--html-full` is passed.
  - Embeds light javascript but only if `--html-full` is passed.

* Page metadata can be added by prefixing the markdown text with an XML section. The following keys are supported:
    ```xml
    <mtx>
        <renderer>
            <!-- output all tags - allows embedding pango markup -->
            <keep_tags>1</keep_tags>
            <!-- never add the Table of Contents -->
            <skip_toc>1</skip_toc>
        </renderer>
        <viewer>
            <!-- do not add the page name to the navigation trail -->
            <track_page>0</track_page>
        </viewer>
    </mtx>
    ```

  - XML is only detected if it starts with `<mtx>`.
  - The markdown parser skips over a leading YAML section.  YAML is only detected if it starts with three dashes alone on a line, and ends with three dots, or three dashes, alone on another line.
  - The YAML and XML blocks are erased on output.

* Pass HTML validation of `--html-full` output document at <https://validator.w3.org>.

### Changes to existing features

* Rename option `--soft-breaks` to `--soft-break`.

* Extend shebang detection to `<!DOCTYPE` and `<html`.

* Viewer: display the usage page if the initial file is not found.

* Recognize dot-relative pathnames as auto-code words.

* Extend the scope of the `--unsafe-html` option to all output.
  modes, viewer included.  This change is mostly meant for text modes but it could also be carefully used to inject Pango Markup in the viewer.
  Beware of the implications:
        ```
        <u>word</u>

        <div>
        ```

  will show an underlined word but also a warning message, "Invalid markup
  string: Unknown tag 'div' on line 1 char 14". Basically, you must be sure that
  your unsafe HTML content only includes tags within the tag set that Pango Markup supports.

### Build

* Add meson-based build for the release package. The Makefile-based build is still the preferred method for code development.

### Translations

* Add Gettext translation template (POT) for translators, and an experimental, AI-based translation file (PO) for French.

* Change: The TEXTDOMAIN and TEXTDOMAINDIR environment variables are no longer supported at runtime.  Translations are loaded from the system's default locale directory. Package integrators can change the path with the `--localedir` meson option.

### Links

[github-markdown-css] -- Minimal amount of CSS to replicate the GitHub style <https://github.com/sindresorhus/github-markdown-css>.  

[Extensions -- Auto-heading links]: <https://github.com/step-/mdview/wiki/Extensions#auto-heading-links>
[github-markdown-css]: <https://github.com/sindresorhus/github-markdown-css>
