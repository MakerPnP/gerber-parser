# Changelog

This project follows semantic versioning.

Possible log types:

- `[added]` for new features.
- `[changed]` for changes in existing functionality.
- `[deprecated]` for once-stable features removed in upcoming releases.
- `[removed]` for deprecated features removed in this release.
- `[fixed]` for any bug fixes.
- `[security]` to invite users to upgrade in case of vulnerabilities.

### Unreleased

- [added] Support for the deprecated moiré macro primitive (gerber spec 8.2.6).
- [added] Support for the deprecated vector line macro primitive, code 2. It's identical to code 20.
- [added] Support for the deprecated lower left line macro primitive, code 22. It's converted to a center line, code 21.
- [added] Support for deprecated single digit G-codes: `G1`, `G2` and `G3`.
- [added] Unicode escapes (`\uXXXX` and `\UXXXXXXXX`) in strings and attribute fields are now decoded, invalid escapes are
  reported using `ContentError::InvalidUnicodeEscape`.
- [changed] Errors now contain the line, the offset in the line, and the command that couldn't be parsed.
  This is a breaking change, `GerberParserErrorWithContext::line` is replaced by `context`, see `ErrorContext`, which is
  also the type of the argument of `ContentError::to_with_context`.
- [fixed] Commands are now separated by `*`, as per the gerber spec, instead of by newlines, so files with multiple commands
  on a line, or everything on a single line, can be parsed.
- [fixed] Errors in commands which are incomplete are no longer ignored.
- [fixed] A macro comment without a `*` at the end of the line no longer hides the macro primitive on the next line.
- [fixed] Apertures which use a macro with a single letter name, e.g. `%AMA*...*%` and `%ADD10A*%`, are no longer
  rejected with an "unknown type" error.
- [fixed] Fixed panic when parsing `.P` object attributes without a reference descriptor and pin number, e.g. `%TO.P,U1*%`.
  They're now kept as user-defined attributes.
- [fixed] Fixed panic when parsing `.GenerationSoftware` file attributes without a vendor and application, e.g.
  `%TF.GenerationSoftware,X*%`. They're now kept as user-defined attributes.
- [fixed] Fixed panic when coordinates use a format with more than 6 decimal places, or are too large. They're now reported
  using `ContentError::CoordinateFormatMismatch`.

### v0.5.0 (2025-12-19)

- [added] Support negative I/J offsets in step-and-repeat.
- [added] Support deprecated modal D01 (gerber spec 8.3): coordinate-only lines after a D01 implicitly repeat it.
- [added] Support keepout file function.
- [added] Support for Altium comments.
- [added] Support deprecated G54 aperture-select prefix.

### v0.4.0 (2025-12-19)

- [added] Support for all gerber commands supported by gerber-types 0.7.0.
- [changed] Stricter error handling for TD commands.

### v0.3.1 (2025-07-25)

- [fixed] Fixed panic when parsing aperture definitions with insufficient arguments.

### v0.3.0 (2025-07-11)

- [added] Proper support for legacy/deprecated gerber command: `IN`.
- [added] Support for G04 comment attributes.
  This is a breaking change, since comments are now wrapped in `CommentContent`.

### v0.2.1 (2025-07-10)

- [added] Support for legacy/deprecated gerber commands: `IP`, `MI`, `SF`, `OF`, `IR`, and `AS`.

### v0.2.0 (2025-06-30)

- [changed] API updates.
- [changed] Updated support for attributes.
- [added] Support for all macros.
- [added] Support for all gerber commands supported by gerber-types 0.4.0.

Note: due to the amount of changes, this changelog is brief, future changelogs should be more detailed.

### v0.1.2 (2022-06-29) and older

Unknown (previous maintainer @NemoAndrea had no changelog file)
