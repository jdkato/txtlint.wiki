Vale's open-minded approach to linting allows it to be useful in a number of different contexts. Below are a few example use cases for you to consider:

## Editors

**Client-Specific Rules**

You'll probably find that many of your clients have certain writer-specific tendencies&mdash;perhaps they overuse certain phrases or misuse a word or two. Vale makes it easy to create rules on an individual basis:

```
styles/
├── client1/
│   ...
├── client2/
│   ...
```

And then you'd simply change your `BasedOnStyles` configuration key:

```ini
[*.{md,txt}]
BasedOnStyles = MainStyleGuide, client1
```

## Writers

**Multiple Style Guides**

Writers often have more than one style guide they need to adhere to at any given moment. Vale's notion of "styles" makes this easy to overcome: just download an existing style or create your own. Then, you can specify which style you want to work with in your config file.  

## Developers

**Continuous Integration**

If you have project-specific writing guidelines (like [Homebrew](https://github.com/Homebrew/brew/blob/master/docs/Prose-Style-Guidelines.md), perhaps), you'll likely want some form of CI. Vale is easy to set up on services like Travis CI and AppVeyor:

```yaml
# .travis.yml
language: go
install:
  - go get https://github.com/jdkato/vale
script:
  - vale docs/
```

Now you can check your documentation style on every commit.

