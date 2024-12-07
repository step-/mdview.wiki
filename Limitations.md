# Limitations

## Conflating list bullets

Commonmark supports conflating list item bullets on a single line. Thus for instance the following two fragments produce a level-3 item:

Regular syntax:
```
*
    *
        * level 3
```

Conflated:
```
*    *   * level 3
```
The conflated version is useful when the levels that come before the level-3 item are empty.
The intended output is a single line consisting of the level-3 list item, suppressing the lines of the empty, lower-numbered levels.

However, the mdview Viewer (and all its text output modes except `--html`) cannot suppress the empty levels.
Thus, when viewed in mdview, the conflated bullet syntax produces three output lines, exactly like the regular syntax.

Regular syntax:

*
    *
        * level 3

Conflated:

*    *   * level 3

## Lists and block quotes

The Viewer's implementation of lists within block quotes and viceversa is far from being complete.
Specifically, text is styled correctly but the indentation of each block can be wrong.

## See also

* [Table rendering limitations]

## 

[Table rendering limitations]: <http://github.com/step-/mdview/wiki/Extensions#table-rendering-limitations>

