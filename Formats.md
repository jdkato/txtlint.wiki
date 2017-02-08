`txtlint` supports Markdown, AsciiDoc, reStructuredText, HTML, LaTeX, and source code. 

The current approach to supporting these formats is simple: 

1. We read through the file line-by-line;
2. as we're reading, we look for certain sections (headings, codeblocks, etc.) and apply scopes to them; and
3. depending on the scope, we either ignore it or lint it.

## Scoping

`txtlint` uses a scoping system to provide greater control over where rules apply. A scope is specified through a *selector* such as `text.paragraph.rst`, which indicates that the rule applies to all paragraphs in reStrucutredText files.

`text` forms then base of all selectors; that is, a rule with a scope of `text` will apply in all contexts. Each subsequent level makes the selector more specific. Here are a few examples:

- `text.comment` (or just `comment`) matches all comments;
- `text.comment.line` matches all line comments;
- `text.heading.md` matches all Markdown headings; and
- `text.html` matches all HTML scopes.

See the sections below to learn more about each format's possible scopes.

## Markdown

`txtlint` applies three scopes to Markdown: `text.paragraph.md`, `text.sentence.md`, and `text.heading.md`.

Indented and raw HTML blocks are ignored. Fenced code blocks are ignored if no info string is provided. If an info string is provided, we try to lint it according to its syntax (see Source Code).

As an example of our Markdown support, we've annotated Markdown Here's [Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) according to how `txtlint` would lint it: [Markdown-Here-Annotated.txt](https://gist.github.com/jdkato/ce10dcb18e0cf6f65d11cfddc26f010e).

## HTML

We support HTML through Go's [HTML5-compliant tokenizer and parser](https://godoc.org/golang.org/x/net/html). HTML gets the same scopes as Markdown: `text.paragraph.html`, `text.sentence.html`, and `text.heading.html`.

`script` and `style` tags are ignored.

## reStructuredText

## AsciiDoc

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