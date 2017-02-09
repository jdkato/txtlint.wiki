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

```yaml
type: existence
message: "Consider removing '%s'"
ignorecase: true
level: warning
tokens:
  - appear to be
  - arguably
```

The most common extension point is the `existence` check. As its name implies, it looks for the *existence* of particular strings.

You may define these strings as elements of lists named either `tokens` or `raw`. The former converts its elements into a word-bounded group by default. For instance,

```yaml
message: "Consider removing '%s'"
tokens:
  - foo
  - bar
  - baz
```
becomes `\b(?:foo|bar|baz)\b`. You can also use the keys `ignorecase` and `nonword` to add `(?!)` and drop the word boundaries, respectively.

`raw`, on the other hand, simply concatenates its elements&mdash;so, something like

```yaml
raw:
  - '(?:foo)\sbar'
  - '(baz)'
```
becomes `(?:foo)\sbar(baz)`.

An `existence` expects its `message` to include a `%s` format specifier, which will be populated with the matched string. So, using the above example, "Consider removing 'foo'" will be printed if we find an occurrence of "foo."


### substitution

```yaml
type: substitution
message: Consider using '%s' instead of '%s'
ignorecase: true
level: warning
map:
  abundance: plenty
  accelerate: speed up
```

A `substitution` check associates a string with a preferred form. If we want to suggest the use of "plenty" instead of "abundance," for example, we'd write:

```yaml
map:
  abundance: plenty
```

The keys  may be regular expressions, but they cannot include nested capture groups:

```yaml
map:
  '(?:give|gave) rise to': lead to # this is okay
  '(give|gave) rise to': lead to # this is bad!
```

Like the `existence` check, `substitution` accepts the keys `ignorecase` and `nonword`.

A `substitution` check can have one or two `%s` format specifiers in its `message`. This allows us to do either of the following:

```yaml
message: "Consider using '%s' instead of '%s'"
# or
message: "Consider using '%s'"
```

### occurrence

```yaml
message: "Sentences should be less than 25 words"
type: occurrence
scope: sentence
level: suggestion
max: 25
tokens:
  - '\b(\w+)\b'
``` 

An `occurrence` check limits the number of times a particular token can appear in a given scope. In the example above, we're limiting the number of words per sentence.

This is the only check that doesn't accept a format specifier in its message.

### repetition

```yaml
type: repetition
message: "'%s' is repeated!"
level: error
scope: paragraph
ignorecase: true
tokens:
  - '\b(\w+)\b'
```

A `repetition`  check  looks for repeated occurrences of its tokens. If `ignorecase` is set to `true`, it will convert all tokens to lower case for comparison purposes.

 