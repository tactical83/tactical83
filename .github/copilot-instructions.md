## Purpose
Short, actionable guidance to help AI coding agents become productive in this repository.

## Big picture (what this codebase implements)
- This checkout contains a Python CLI-style package laid out under `src/robocop` (example: `src/robocop/run.py`).
- Primary responsibilities are split into two major subsystems:
  - Linter: implements rule discovery, rule filtering and issue reporting (classes named like `RobocopLinter`, modules under `src/robocop/linter/`).
  - Formatter: implements file formatting and whitespace rules (classes like `RobocopFormatter`, modules under `src/robocop/formatter/`).
- A `ConfigManager`/`config` object is used to centralize CLI options into typed config objects which are then passed to runners.

## Key files to inspect (start here)
- `src/robocop/run.py` — CLI entrypoint using `typer` and `click`. Shows how CLI flags map to `config.*` dataclasses and how `RobocopLinter` / `RobocopFormatter` are constructed.
- `src/robocop/linter/runner.py` — linter entry points and orchestration (look here to add/route new rules).
- `src/robocop/linter/rules.py` — rule registration, filtering, severity handling.
- `src/robocop/formatter/runner.py` — formatter orchestration and formatter registration.
- `src/robocop/migrate_config.py` — helper used by `robocop migrate` for config file changes (important for backwards-compatibility edits).

## Patterns & conventions (what to preserve)
- CLI layer (in `run.py`) must only translate CLI args into `config.*` typed objects and hand them to a `ConfigManager` — keep this separation.
- Options are defined using `typing.Annotated` + `typer.Option` so maintain the same style when adding flags.
- Use existing config dataclasses (e.g. `WhitespaceConfig`, `FormatterConfig`, `LinterConfig`, `FileFiltersOptions`) rather than passing raw dicts.
- Output uses `rich.console.Console` for human-friendly output. Preserve the use of `Console` when adding human-facing messages.
- For programmatic API/tests: `check_files(..., return_result=True)` returns a list of `Diagnostic` objects instead of exiting — prefer that mode in unit tests and programmatic integrations.

## Common tasks / developer workflows
- Run the CLI module directly (no install required):
  - `python -m robocop.run list rules` (or `python -m robocop.run check --help`)
  - If the package is installed via `pip install -e .`, the console script `robocop` will be available.
- When changing CLI flags, update `src/robocop/run.py` and the corresponding `config.*` dataclass in `src/robocop/config.py` (if applicable).

## Where to add new rules / formatters
- Add new linter rules under `src/robocop/linter/` and register them in the rules registry used by `linter.rules`.
- Add new formatters under `src/robocop/formatter/` and register them in the formatter registry used by `formatter.runner` and referenced from `FormatterConfig`.

## Integration points and external deps
- Uses `typer`/`click` for CLI, `rich` for console output. Keep third-party usage consistent with existing imports.
- Configuration files expect `tool.robocop` (and optionally `tool.robotidy`) sections; `migrate_config` will convert older formats.

## Small examples (copyable)
- List disabled rules (from `run.py` help text):
  - `python -m robocop.run list rules --filter DISABLED`
- Print formatter docs:
  - `python -m robocop.run docs <formatter_name>`

## Editing guidance for AI agents
- Preserve public CLI flags and config dataclass shapes. Changing shapes requires coordinated updates to `run.py`, `ConfigManager`, and call sites.
- When modifying output text, prefer `Console.print()` and keep existing message structure (tests or integrations may rely on it).
- Avoid changing import paths of `RobocopLinter` / `RobocopFormatter` — these are central orchestration classes.

## Where to look for tests and how to run them
- Search for `tests/` or `pytest` in the repository. If none exist, prefer running CLI module directly (see examples above) for quick smoke tests.

If anything above is unclear or you want more coverage on tests/build steps or other directories I didn't inspect, tell me which area to expand and I'll update this file.
