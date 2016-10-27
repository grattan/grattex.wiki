# Footnotes exceeding 100.

If the number of footnotes exceed 100, then the `footnote` counter is larger than 100 and the footnote text will look like

```
99. This is a footnote well spaced from the footnote number
100.This is a footnote too close to the footnote number.
```

As a work-around type `\afterpage{\CenturyFootnote}` on the page preceding the page where footnote 100 appears. This is something that should be done at the last minute. 

An automatic solution is being worked on. 

