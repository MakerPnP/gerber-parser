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
- [changed] Operations (`D01`, `D02` and `D03`) are now parsed strictly, anything unexpected in the command is reported
  using `ContentError::NoRegexMatch`. Previously the unexpected part was ignored, without an error.
  These are now errors, and were previously parsed using the wrong coordinates or operation:
  - Decimal points, e.g. `X1.5Y2D02*` was parsed as `X5Y2D02*`.
  - Spaces, or other unexpected characters, between coordinates, e.g. `X100 Y200D02*` was parsed as `Y200D02*`.
  - Coordinates in the wrong order, e.g. `Y5X3D02*` was parsed as `X3D02*`.
  - I/J offsets on a move or flash, e.g. `X1Y2I3J4D02*` was parsed as `X4D02*`.
  - Multiple operations without a `*` between them, e.g. `X1Y1D01X2Y2D01*` was parsed as `X2Y2D01*`.
  - Unknown D-codes after coordinates when `D01` is modal, e.g. `X1Y2D04*` was parsed as `X4D01*`.
  - Aperture selection combined with `G01`, `G02` or `G03` when `D01` is modal, e.g. `G01D10*` was parsed as `G01X10D01*`.

  These are now errors, and were previously parsed as probably intended, even though the gerber spec doesn't allow them:
  - Spaces between `G01`, `G02` or `G03` and an operation, e.g. `G01 X5Y6D01*`. The G-code itself is still used.
  - Letters without a number, e.g. `XY100D02*` and `X100YD02*`.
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
- [fixed] Coordinates and offsets with an explicit `+` sign, e.g. `X+100Y+200D02*`, are now parsed correctly. Previously the
  digits could be assigned to the wrong axis, without an error.
- [fixed] Interpolation commands which omit both X and Y, e.g. `I1000J0D01*` for a full circle, are no longer rejected with
  an "unknown command" error.
- [fixed] Decimals without a digit before the decimal point, e.g. `.5`, are now supported by the `LR`, `LS`, `OF`, `SF` and
  `SR` commands. In macros, and their parameters, they're now values instead of expressions.
- [fixed] Decimals with an explicit `+` sign are now supported by the `SR` command.
- [fixed] Errors for malformed `LS` commands now contain the `LS` regular expression, instead of the one for `LM`.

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
