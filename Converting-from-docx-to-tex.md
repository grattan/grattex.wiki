Converting from docx to tex consists of a number of laborious steps:

1. Running `pandoc` on the docx file to produce a raw tex file
2. Removing tables, figures, the front matter, and the back matter.
2. Removing spurious Word formatting that was respected by `pandoc`.
3. Confirming the tex file compiles as-is.
3. Attaching the `grattan.cls` file to the location.
3. Putting captions in for figures and tables.
3. Reinserting tables, figures, and the contents page.
3. Inserting citations.

The above steps are in order, but are not strict.

## Running `pandoc`

Save the docx file to a particular directory, renaming it so that it does not contain any spaces. Suppose the docx file is called `foo.docx` and the output `tex` file you want to call `bar.tex`

Then open up a command prompt or terminal, `cd` to your director, then type

```bash
pandoc --no-wrap --chapters -s foo.docx -o bar.tex
```

(if `pandoc` complains about `--no-wrap` try `--wrap=non`
