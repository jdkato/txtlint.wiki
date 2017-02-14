Vale supports Markdown, AsciiDoc, reStructuredText, HTML, LaTeX, and source code. 

The current approach to supporting these formats is simple: 

1. We read through the file line-by-line;
2. as we're reading, we look for certain sections (headings, codeblocks, etc.) and apply scopes to them; and
3. depending on the scope, we either ignore it or lint it.

You can run `vale --debug file` to have `file` annotated line-by-line according to how it was linted. For example, here's an annotated version of Markdown Here's Cheatsheet: [Markdown-Here-Annotated.txt](https://gist.github.com/jdkato/ce10dcb18e0cf6f65d11cfddc26f010e). If you come across a bug, feel free to create [an Issue](https://github.com/jdkato/txtlint/issues/new).

## Scoping

Vale uses a scoping system to provide greater control over where rules apply. A scope is specified through a *selector* such as `paragraph.rst`, which indicates that the rule applies to all paragraphs in reStrucutredText files.

`text` forms the base of all selectors&mdash;a rule with a scope of `text` will apply in all contexts. Each subsequent level makes the selector more specific. Here are a few examples:

- `comment` matches all comments;
- `comment.line` matches all line comments;
- `heading.md` matches all Markdown headings; and
- `text.html` matches all HTML scopes.

See the sections below to learn more about each format's possible scopes.

## Markdown

Vale applies four scopes to Markdown: `text.md`, `paragraph.md`, `sentence.md`, and `heading.md`.

Indented and raw HTML blocks are ignored. Fenced code blocks are ignored if no info string is provided. If an info string is provided, we try to lint it according to its syntax (see Source Code). For example,


    ```js
    console.log("hi") // This is a comment
    ```

would be linted as JavaScript. Inline code such as `` `foo` `` is also ignored.

## HTML

HTML gets four scopes: `text.html`, `paragraph.html`, `sentence.html`, and `heading.html`.

`script` and `style` tags are ignored.

## reStructuredText

Vale applies four scopes to reStructuredText: `text.rst`, `paragraph.rst`, `sentence.rst`, and `heading.rst`.

Code blocks are linted according to their syntax. For example, 

```rst
.. code:: python

  def my_function():
      """just a test"""
      print("bye")
```
would be linted as Python source code. If a syntax isn't recognized or isn't provided, the block is ignored. Inline literals such as ```` ``foo`` ```` are also ignored.

## AsciiDoc

Vale applies four scopes to Asciidoc: `text.adoc`, `paragraph.adoc`, `sentence.adoc`, and `heading.adoc`.

Like Markdown and reStructuredText, Asciidoc code blocks will be linted if a syntax is provided:

```adoc
[source, python]
----
def foo():
    """
    This will be linted as Python.
    """
    obviously = False
----
```

## LaTeX

LaTeX is only scoped as `text.tex`.

## Source Code

|   Syntax   |          Extensions         |                                                        Tokens (scope)                                                       |
|----------|---------------------------|---------------------------------------------------------------------------------------------------------------------------|
| C          | .c, .h                      | `//` (text.comment.line.ext), `/*...*/` (text.comment.line.ext), `/*` (text.comment.block.ext)                              |
| C#         | .cs, .csx                   | `//` (text.comment.line.ext), `/*...*/` (text.comment.line.ext), `/*` (text.comment.block.ext)                              |
| C++        | .cpp, .cc, .cxx, .hpp       | `//` (text.comment.line.ext), `/*...*/` (text.comment.line.ext), `/*` (text.comment.block.ext)                              |
| CSS        | .css                        | `/*...*/` (text.comment.line.ext), `/*` (text.comment.block.ext)                                                            |
| Go         | .go                         | `//` (text.comment.line.ext), `/*...*/` (text.comment.line.ext), `/*` (text.comment.block.ext)                              |
| Haskell    | .hs                         | `--` (text.comment.line.ext), `{-` (text.comment.block.ext)                                                                 |
| Java       | .java, .bsh                 | `//` (text.comment.line.ext), `/*...*/` (text.comment.line.ext), `/*` (text.comment.block.ext)                              |
| JavaScript | .js                         | `//` (text.comment.line.ext), `/*...*/` (text.comment.line.ext), `/*` (text.comment.block.ext)                              |
| LESS       | .less                       | `//`(text.comment.line.ext), `/*...*/` (text.comment.line.ext), `/*` (text.comment.block.ext)                               |
| Lua        | .lua                        | `--` (text.comment.line.ext), `--[[` (text.comment.block.ext)                                                               |
| Perl       | .pl, .pm, .pod              | `#` (text.comment.line.ext)                                                                                                 |
| PHP        | .php                        | `//` (text.comment.line.ext), `#` (text.comment.line.ext), `/*...*/` (text.comment.line.ext), `/*` (text.comment.block.ext) |
| Python     | .py, .py3, .pyw, .pyi, .rpy | `#` (text.comment.line.ext), `"""` (text.comment.block.ext)                                                                 |
| R          | .r, .R                      | `#` (text.comment.line.ext)                                                                                                 |
| Ruby       | .rb                         | `#` (text.comment.line.ext), `^=begin` (text.comment.block.ext)                                                             |
| Sass       | .sass                       | `//` (text.comment.line.ext), `/*...*/` (text.comment.line.ext), `/*` (text.comment.block.ext)                              |
| Scala      | .scala, .sbt                | `//`(text.comment.line.ext),                                                                                                |
| Swift      | .swift                      | `//` (text.comment.line.ext), `/*...*/` (text.comment.line.ext), `/*` (text.comment.block.ext)                              |