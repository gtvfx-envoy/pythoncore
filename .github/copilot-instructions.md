# GitHub Copilot Instructions for Python Development

This file contains coding standards and guidelines that GitHub Copilot should follow when providing code suggestions for this repository.

## Style Guide

Generally, we follow the **PEP 8 style guide** with the following specific modifications and additions:

### Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Package and Module Names | `snake_case` | `my_module` |
| Class Names | `UpperCamel` | `MyClass` |
| Function Names | `camelCase` | `myFunction` |
| Property Names (`@property`) | `snake_case` | `my_property` |
| Variable Names | `snake_case` | `my_variable` |
| Class Variable Names | `snake_case` | `class_variable` |
| Constant Class Variable Names | `UPPER_SNAKE` | `CLASS_CONSTANT` |

**Important:** We use `camelCase` for function names to differentiate functions from variables at a glance. This also applies to stored lambda and partial functions.

**Properties use `snake_case`** because they are accessed without parentheses, making them syntactically indistinguishable from attributes. Using `snake_case` signals "read me like data" and matches Python's own stdlib conventions (`Path.parent`, `Popen.returncode`, etc.).

### Never Override Python Built-ins

**CRITICAL RULE:** Never use variable names that shadow Python built-in functions or types (`id`, `type`, `list`, `dict`, `set`, `str`, `input`, `open`, `filter`, `dir`, `exit`, `format`, `hash`, `len`, and similar). Shadowing prevents using that built-in later in the same scope and confuses readers who expect built-in behavior.

```python
# BAD - overrides built-ins
type = "Window"
dir = "C:/temp"
filter = "*.max"

# GOOD - descriptive names instead
asset_type = "Window"
directory = "C:/temp"
file_filter = "*.max"
```

### Line Length

- **Target**: under **80 characters** when possible; **hard limit of 100**.
- Only break a line when it approaches or exceeds the limit — don't break lines that
  already fit comfortably just for the sake of it.

## Docstring Standards

We follow **Google Style Python docstrings** as documented at:
https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html

**Critical rule:** a multi-line docstring must end with one blank line before the
closing `"""` (a single-line docstring does not need one).

Use these sections, in order, including only the ones relevant to a given docstring:
summary line → extended description (optional) → `Args` → `Returns` (or `Yields` for
generators) → `Raises` → `Note(s)` → `Example(s)` → `Attributes` (classes) → `Todo`.

```python
def exampleFunction(param1: int, param2: str = None) -> bool:
    """Brief one-line summary.

    Args:
        param1: Description of the first parameter.
        param2: Description of the second parameter. Defaults to None.

    Returns:
        Description of the return value.

    Raises:
        ValueError: If param1 is negative.

    Note:
        Any additional caveat worth calling out.

    """
```

- Omit `self`/`cls` from a method's `Args` section.
- For classes, document public attributes in an `Attributes:` section on the class's
  own docstring, not `__init__`'s.
- For `@property` getters, put the type at the start of the summary line, e.g.
  `"""str: Description."""`.
- For usage examples, use doctest-style `>>>` blocks under an `Examples:` section;
  bullet (`-`) each one if there's more than one.
- Note when a method overrides a parent class method (e.g. start the summary with
  `"""Override: ..."`).

### Exception Standards
**Try to catch specific exceptions rather than using a broad `Exception` catch.**

### DRY Principle (Don't Repeat Yourself)

Prioritize code reuse over duplication: when you see the same logic repeated across
two or more methods, extract it into a shared helper and call that from each call
site instead. When adding a new reusable helper, also update existing duplicated call
sites to use it rather than leaving the old copies in place.
