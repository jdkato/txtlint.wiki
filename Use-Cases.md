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

## Developers

## Continuous Integration

