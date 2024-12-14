# Changes since version 2024.12.08

### New features

* HTML preview of the search results page.

  It is now possible to export the search results page to the HTML browser.
  Markdown links in the search results page are modified so that they use
  relative paths. This makes the exported HTML page easier to repurpose
  following some of the examples from the MDVIEW MTX wiki.

### Changes to existing features

* Change the Viewer's rendering of empty link text from "⯅⯅" to "{-}".

### Fixed

* Fix: "Viewer shows indented ATX heading as body text".
  This bug only occurred when auto-heading links were enabled. Test case added.

* Fix: "Link in search results page isn't fully underlined".

* Fix: "Empty link text in search results page".

* Fix: "`-Wmaybe-uninitialized`" compiler warning.

### Links

[Commit log](<https://github.com/step-/mdview/compare/2024.12.08...2024.12.14>)

