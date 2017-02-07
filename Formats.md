`txtlint` supports Markdown, Asciidoc, reStructuredText, HTML, LaTeX, and source code. 

The current approach to supporting these formats is simple (and likely suboptimal&mdash;I expect the strategy to change prior to v1.0.0): 

1. We read through the file line-by-line;
2. as we're reading, we look for certain sections (headings, codeblocks, etc.) and apply scopes to them; and
3. depending on the scope, we either ignore it or lint it.


## Scoping 

## Markdown

`txtlint` applies three scopes to Markdown: `text.paragraph.md`, `text.sentence.md`, and `text.heading.md`.

Indented and raw HTML blocks are ignored. Fenced code blocks are ignored if no info string is provided. If an info string is provided, we try to lint it according to its syntax (see Source Code).

As an example of our Markdown support, we've annotated Markdown Here's [Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) according to how `txtlint` would lint it: [Markdown-Here-Annotated.txt](https://gist.github.com/jdkato/ce10dcb18e0cf6f65d11cfddc26f010e). 

## Source Code