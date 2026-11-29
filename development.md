# Development Guide

**There are no hard rules; these are guidelines.** The one rule that must be followed: the `main`
branch is linear, and we rebase instead of merging.

This guide is adapted from [snaphop-yaml's](https://github.com/snaphop/snaphop-yaml/blob/main/development.md).
The [README](README.md) says how jsonl is tested, what testing found, and how it is released.

## Git Workflow

Keep git commit titles under 72 chars.

PR branches done by humans should be squashed before being merged if the history is not worth
preserving or is confusing. Agents should not squash until told to.

An agent coauthors commits that make novel additions to the code base (a `Co-Authored-By`
trailer). Novel means complicated logic. It does not mean unit tests, refactoring, trivial
documentation adjustments, dependency updates and other mechanical changes. If in doubt, the
agent asks.

An agent does not release, push a tag or deploy unless asked to.

## Build

Always build with `./mvnw`, not a system installed `mvn`. `.sdkmanrc` names the JDK we build with.

```
./mvnw verify
```

Every warning fails it: javac lint, doclint, [Error Prone](https://errorprone.info) and
[NullAway](https://github.com/uber/NullAway) in JSpecify mode.

## Testing

Prefer end to end tests: JSON in, values or refusals out.

Do not write unit tests that are not end to end just to improve code coverage.

### Golden strings

Assert a string whole. When a test checks a string the code makes (an error message, a warning,
written output, a `toString()`), it compares the entire string with `assertEquals`, the expected
string written as a Java text block (`"""`) when it is more than a line. A one-line string may be
a plain string literal. Do not use `contains`, `startsWith`, `endsWith` or a regular expression on
it: a partial assertion lets the rest of the string change unnoticed, while a golden string shows
the reader exactly what a user sees, and any change to it shows in the diff.

```java
assertEquals("""
    [
      1,
      "two"
    ]""", JsonWriter.ofBytes().indent("  ").value(List.of(1, "two")).toString());
```

Where part of a string can't be known in advance (a location in random input, a temporary path, a
hash code, a time), replace only that part with a placeholder such as `{location}` and compare the
rest whole. Where the test knows the part, it builds it into the expected string instead. Where
any of a few strings is right, compare with the whole of each.

```java
String message = e.getMessage().replaceFirst(" at line \\d+, column \\d+ \\(offset \\d+\\)$", " at {location}");
assertEquals("A string is longer than the limit of " + limit + " bytes at {location}", message);
```

Partial matching is fine where a test is not checking a string's content: deciding what input it
generated, or recognizing that an oracle (another library) failed.

## Code Style

Keep the existing tab indentation and follow surrounding formatting.

Limits and other settings belong to a reader, set on its builder: never a global variable or a
system property.

## Writing documentation

Never use a hyphen or dash as a parenthetical or some form of clause injection. Use multiple
sentences, colons, semicolons, parentheses, or best of all structured documentation.
