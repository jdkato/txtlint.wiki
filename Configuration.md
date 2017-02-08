`txtlint` looks for its configuration in a file named `.txtlint` or `_txtlint`. This file may be located in the current working directory or `$HOME`. If config files are present in both locations, the working directory's takes precedence.

The basic structure of a config file is as follows:

```ini
# Core settings
StylesPath = path/to/my/project/styles/directory
MinAlertLevel = warning # suggestion, warning or error

# Global settings (applied to every syntax)
[*]
BasedOnStyles = TheEconomist
txtlint.Editorializing = YES
...

# Syntax-specific settings
# These overwrite any conflicting global settings
[*.{md,txt}]
...
```

## Examples