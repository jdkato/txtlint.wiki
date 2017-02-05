`txtlint` is built around the notion of "styles," which are directories containing individual "rule" definitions&mdash;for example, you might have a structure like

```
styles/
├── base/
│   ├── ComplexWords.yml
│   ├── SentenceLength.yml
│   ...
├── blog/
│   ├── TechTerms.yml
│   ...
└── docs/
    ├── Branding.yml
    ...
```

where *base*, *blog*, and *docs* are your styles. The [YAML](http://yaml.org/) files are rule definitions that include the following keys: 

- The `type` of check you're extending;
- a `message` to be displayed to the user;
- the severity `level` of failing this check (suggestion, warning or error);
- the `scope` the check operates on (see [File Formats]() to learn about scoping); and
- check-specific data (see Check Types).

## Check Types

`checks` provide a high-level way to extend `txtlint`. They perform operations such as checking for consistency, counting occurrences and suggesting changes.

[`txtlint`](https://github.com/jdkato/txtlint/tree/master/rule) and its reference styles, [The Economist](https://github.com/jdkato/txtlint/tree/master/styles/TheEconomist) and [`write-good`](https://github.com/jdkato/txtlint/tree/master/styles/write-good), provide examples of how you can write your own rules.

### existence

The most common extension point is the `existence` check. As its name implies, it looks for the *existence* of particular strings.

You may define these strings as elements of lists named either `tokens` or `raw`. The former converts its elements into a word-bounded group by default. For instance,

```yaml
tokens:
  - foo
  - bar
  - baz
```
becomes `\b(?:foo|bar|baz)\b`. You can also use the keys `ignorecase` and `nonword` to add `(?!)` and drop the word boundaries, respectively.

`raw`, on the other hand, simply concatenates its elements&mdash;so, something like

```yaml
raw:
  - (?:foo)\sbar
  - (baz)
```
becomes `(?:foo)\sbar(baz)`.

### substitution

### occurrence

### consistency

### conditional

### script
