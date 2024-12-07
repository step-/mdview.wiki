# Known Bugs

## Strong and emphasized styles ignored in link text

The GUI viewer and ANSI text output do not recognize the **strong** and
*emphasized* styles when applied to link text. Both interior and exterior
styles fail to render. For example, consider the following Markdown syntax:

Markdown:
```
    [***interior***](http://) styles  
    ***[exterior](http://) styles***
```

The rendered output appears as follows (view this page with mdview to observe the bug):

[***interior***](http://) styles  
***[exterior](http://) styles***

This issue marginally limits the visual presentation of links, potentially impacting the user experience.
