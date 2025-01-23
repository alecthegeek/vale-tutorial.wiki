# Managing Different Files in a Project

# What are file formats?

Vale has build in support to parse a number of markup formats:

* Markdown
* HTML5
* Emacs Org mode
* Code comments (various languages)

In addition Vale supports other markup formats with the addition of helper
programs.

* AsciiDoc
* Dita
* reStructuredText
* XML

Each format is associated with some default file extensions. So for example
if your file name ends with `.md`, `.mdown`, `.markdown`, or `.markdn` then
it will be treated as Markdown.

Consult the fine [manual](https://vale.sh/docs/formats/markdown)
for other formats and their default extensions

# Other File Extensions

If another file extensions are used (as an example we might use
an extension of `.hugo` for the Markdown content on Hugo
website) then Vale needs to know how to parse the markup.

This is achieved by adding a format association in the
`.vale.ini` file. E.g.

```ini
[formats]
hugo = markdn

; Settings for Hugo Files
[*.markdn]  ; use a different extension

BasedOnStyles = Vale, ProjectStyle

Vale.Spelling = NO

; Settings for Markdown Files
[*.md]
BasedOnStyles = Vale, Google, ProjectStyle

Vale.Spelling = NO
```

**Note**: This will ensure all files that end with `.hugo`:

* Are parsed as Markdown files

* Use the format specific settings for Markdown given in `[*.markdn]` section.


