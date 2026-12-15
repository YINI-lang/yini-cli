# CHANGELOG

**Changelog** for `yini-cli`.

## 2.0.1 - 2026 Dec
- **Security:** Updated `yini-parser` to `2.0.1` and dependencies to address newly discovered vulnerabilities.

## 2.0.0 - 2026 Nov
- Updated parsing to align with the YINI Specification RC 7 rules:
  * **Updated:** Upgraded `yini-parser` from `1.7.0` to `2.0.0`, adding escaped-string prefixes, multiline command strings, and parsing fixes.
  * **Changed:** Duplicate sections now produce errors in both strict and lenient modes.
  * **Changed:** Large integers now use JavaScript `bigint` values to preserve their exact values. JSON output currently fails when these values are present.

## 1.6.4 - 2026 Oct
- **Updated:** Upgraded `yini-parser` to `1.7.0` giving features like faster parsing, with local benchmarks showing 24–33% faster median parsing across three large workloads. 
- **Security:** Resolved several significant security vulnerabilities in dependencies; no known dependency vulnerabilities remain.
  
## 1.6.4-beta - 2026 Oct

- **Updated:** Upgraded `yini-parser` from `1.6.3` to `1.7.0-beta`.
- **Fixed:** Disabled the parser's direct diagnostic logging in `parse`. The CLI continues to report parse failures itself, while `--best-effort` emits recovered output without unexpected stderr messages.

## 1.6.3 - 2026 Oct
- **Changed:** The minimum supported Node.js version is now 22 (to align with GitHub). Node.js 18 and 20 are no longer supported.
- **Fixed:** Parse option conflicts now fail cleanly without exposing internal stack traces. The CLI rejects multiple output formats, rejects combining `--overwrite` with `--no-overwrite`, and requires `--max-errors` to be a positive integer without trailing or fractional input.
- **Fixed:** Strengthened parse output-file protection so alternate paths, symbolic links, and hard links cannot cause the input file to be overwritten.
- **Fixed:** Corrected `npm run run:info` to invoke the `info` command and corrected the JavaScript serializer's reported format.
- **Improved:** Recursive directory validation now uses deterministic ordering and detects previously visited directories, preventing symbolic-link cycles from causing unbounded traversal.
- **Improved:** Expanded CLI and serializer coverage for warning policies, quiet and silent output, best-effort parsing, early termination, JSON statistics, input collection, output-file safety, escaping, and malformed or conflicting options. All previously skipped tests are now active.
- **CI:** The full regression suite now runs across Node.js 22 and 24 on Linux, Windows, and macOS. Installed-package and post-merge smoke workflows now have distinct names and responsibilities, and the installed package is exercised with help, version, info, parse, and validate commands.

## 1.6.2 - 2026 August
- **Updated:** Updated dependency `yini-parser` to the latest version `1.6.2`.

## 1.6.1 - 2026 August
- **Added:** Added the command `check` as alias for the command `validate`.
- **Added:** Added `--ignore <glob...>` to `validate` and `check` for excluding matching files during directory validation, including recursive patterns such as `**/*.invalid.yini`.
- **Fixed:** Resolved all 9 package vulnerabilities, bringing the total to zero.

## 1.5.1 - 2026 June
- Bumped dependency `yini-parser` to `^1.6.1` with the following changes:
  * **Fixed:** Aligned parser behavior with the external `yini-test-suite` conformance suite for shebang comments, misplaced `@yini` directives, and triple-quoted string line endings.
  * **Fixed:** `#!` lines after `@yini` are now treated as comments; misplaced `@yini` directives now produce syntax errors in both modes.
  * **Fixed:** Triple-quoted raw and Classic strings now normalize `CRLF`/`CR` line endings to `LF` for stable cross-platform output.
  * **Fixed:** Diagnostic line numbers now stay correct after shebang lines and strict-mode trailing-comma errors.
  * **Fixed:** Removed the outdated strict-mode implementation warning; strict mode now targets the latest YINI Specification RC 6.
  * **Improved:** Parse errors now use concise `YiniParseError` messages, including clearer strict-mode `/END` diagnostics.

## 1.5.0 - 2026 June
- Bumped dependency `yini-parser` to `^1.6.0` with **YINI Specification RC 6** parser support, which brings:
  - Improved parser diagnostics and structured issue reporting.
  - Support for the latest RC 6 mode-declaration behavior.
  - Improved handling of duplicate sections and duplicate keys.
  - Improved section marker parsing, including marker separators.
  - Improved string concatenation validation.
  - Improved EOF handling for files without a final trailing newline.
  - And more.

- **Improved:** Included `docs/CHANGELOG.md` in the package.
- Fixed CLI parse error reporting so parse failures are printed by `yini-cli` instead of relying on the parser library to write diagnostics directly to `stderr`.
- Updated validation behavior to support the newer parser diagnostics model, including `passed-with-warnings` results for valid files that produce warnings.
- Updated tests and fixtures for the newer parser behavior, including coverage for valid files without a final newline at EOF.
- Confirmed that `yini-cli` remains quiet by default for JSON validation output, while text-mode validation still reports user-facing diagnostics where appropriate.

## 1.4.0 - 2026 Apr
- Bumped dependency `yini-parser` to `^1.5.0` which brings:
  - **Updated** to match **YINI Specification RC.5**: includes synced grammar files and the latest section-header parsing rules.
  - **Stricter**, more predictable strict mode: now requires exactly one explicit top-level section and a closing `/END` terminator.
  - **Improved** parser reliability overall: better handling of null/empty values, cleaner `throwOnError` behavior, and expanded validation and test coverage.
- **Added:** New `validate` command.
  ```txt
  Validate one or more YINI files.

  <file>       Validate a single file.
  <directory>  Validate all .yini files in the directory.

  You can provide multiple files and directories, separated by spaces.

  Options:
    --warnings-as-errors  Treat warnings as errors for exit code purposes.
    --stats               In text mode, stats only shown when file mode validates exactly one file.
    --format <type>       Output format for validation results: text | json (choices: "text", "json",
                          default: "text")
    --fail-fast           Stop after first file that fails validation.
    --max-errors <n>      Stop after N total errors (across files).
    --no-recursive        Do not scan subdirectories.
    -h, --help            Display full help for all commands.
  ```
- **Changed:** The short flag for strict mode is now `-S` (capital). Lowercase `-s` is now reserved for `--silent`, which aligns better with common CLI conventions.
- **Improved:** Improved the usability of the `parse` command.
- **Improved:** Test fixtures and CLI tests were reorganized for better clarity, separation, and Windows-safe argument handling.

## 1.3.4 - 2026 Apr
- **Promoted** YINI CLI is now considered stable (non-beta) after iterative beta releases and refinements.
- **Fixed:** Rebuilt the project and reduced reported from 9 vulnerabilities (5 moderate, 4 high) to 0.
- **Updated:** Bumped dependency `yini-parser` to `^1.4.3`.

## 1.3.4-beta - 2026 Mar
- **Updated:** Bumped dependency `yini-parser` to `^1.4.3-beta` that consists of:
  - Fixed: Error messages and thrown parse errors now include correct line and column information again.
  - Improved: Syntax and string-related parse errors are now clearer and more consistent.
  - Improved: Reduced some duplicate follow-up errors during recovery after invalid input.

## 1.3.3-beta - 2026 Mar
- **Updated:** Bumped dependency `yini-parser` to `^1.4.2-beta`.

## 1.3.2-beta - 2026 Mar
- **Updated:** Bumped dependency `yini-parser` to `^1.4.1-beta`.
- **Fixed:** `parse` now returns a non-zero exit code for invalid input that does not produce usable parsed output.
- **Improved:** Better alignment with the latest parser diagnostics and recovery behavior.
- **Improved:** `parse` command file output behavior.
  - Added fast pre-check to skip parsing when the destination is newer than the source.
  - Centralized output write policy and skip detection.
- **Improved:** Avoid unnecessary file rewrites when generated output is unchanged.

## 1.3.1-beta - 2026 Mar
- **Improved:** `parse` command file write policy.
  - Destination files newer than the source are now **skipped with a warning** instead of causing an error.
  - Helps prevent unnecessary build failures in CI pipelines and static site generators (e.g. Astro).
- **Improved:** Output files are only rewritten when the generated content has actually changed, reducing redundant file writes.

## 1.3.0-beta - 2026 Mar
- **Updated:** Bumped dependency `yini-parser` to `^1.4.0-beta`.
- **Added:** CLI now supports parsing/validating **Classic (C) strings** (escape sequences) via the updated parser.
- **Note:** Default (raw) strings are unchanged (backslashes `\` and `\n` remain as-is unless using `c"..."` / `C'...'`).
- **Added:** New output formats for the `parse` command:
  - `--yaml` to export parsed data as **YAML**
  - `--xml` to export parsed data as **XML**
- **Refactored:** Output format handling internally to improve robustness, simplify debugging, and make the code easier to test and maintain.

## 1.2.1-beta - 2026 Feb
- **Improved:** `validate` command:
  - Strengthened `validate` command diagnostics handling and metadata guards.
  - Replaced unsafe internal assertions with controlled error handling.
  - Improved silent mode behavior and exit code consistency.

## 1.2.0-beta - 2026 Feb
- **Improved:** Updated `--help` to display full help for all commands, while preserving command-specific help through `yini help <command>`.
- **Changed:** Showing extended information now uses the `info` command only. The global `--info` option has been removed — please use `yini info` instead.
- **Updated:** `parse` command:
  - Deprecated `--pretty` (JSON is now the default; use `--json` explicitly if desired).
  - `--compact` now outputs compact JSON (no whitespace).
  - Added `--js` option to output JavaScript-style objects.
  - Improved `--output` file handling:
    - By default, the output file is written only if it does not exist or is older than the source YINI file.
    - Added `--overwrite` to always replace existing files.
    - Added `--no-overwrite` to prevent replacing existing files.

## 1.1.1-beta - 2025 Dec
- **Updated:** Updated to use the latest YINI Parser version `1.3.2-beta` from `1.3.0-beta`.

## 1.1.0-beta - 2025 Sep
- **New command:** New command `validate` to validate parsing of a YINI file.
- **Added** --strict as global option, to enable parsing in strict mode.
- **Added** -q, --quiet as global option, to reduce output (show only errors).
- **Added** --silent as global option, will suppress all output (even errors, exit code only).
- **CI/Tooling (GitHub Actions):** Added security and quality checks:
  - **Security:** CodeQL, dependency checke (`npm audit`) + lockfile-lint, Gitleaks (SARIF), Semgrep (SARIF).
  - **CI CLI test**.
  - **Regression tests:** run across a Node/OS matrix.
  - **Releases:** npm publish with provenance (tag-driven).
- Removed per-command --strict flags.

## 1.0.3-beta - 2025 Sep
- **Updated:** Now uses latest `yini-parser` library `v1.1.0-beta`, for greatly improved parsing, compatibility, and error handling with more descriptive and accurate error messages.

## 1.0.2-beta - 2025 Aug
- Bumped internal YINI Parser library to version 1.0.2-beta, which fixes and improves number parsing to fully support negative values and edge cases for integers, floats, hexadecimal, binary, octal, duodecimal, and exponential numbers.
- Added this file into the repo.

---

**^YINI ≡**  
> A simple, structured, and human-friendly configuration format.  

[yini-lang.org](https://yini-lang.org) · [YINI on GitHub](https://github.com/YINI-lang)  
