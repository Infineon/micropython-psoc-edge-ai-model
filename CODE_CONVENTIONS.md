# Code conventions

These are the project's baseline conventions; no formatter or linter is currently enforced. Follow the style of the surrounding code and keep changes focused.

## Coding

- C/H (CM55 firmware in `cm55_firmware/`, shared headers in `shared/`): use four spaces for indentation and open function bodies with the brace on its own line, as in the existing sources.
- Use `snake_case` for functions and variables, prefixed with the module name (for example `tflm_engine_init`), `UPPER_SNAKE_CASE` for macros and constants, and a `_t` suffix for typedefs. Mark file-local functions and state `static`, with an `s_` prefix on module state variables.
- New C source files start with the existing license header (`Copyright (c) <year> Infineon Technologies AG` and `SPDX-License-Identifier: MIT`).
- Add comments for non-obvious behavior, hardware constraints, and wire-protocol layouts; document public functions in their headers.
- Python (`tools/`, `docs/conf.py`): use four spaces and `snake_case`, and keep scripts runnable with a plain `python3` installation.
- Code vendored under `deps/` keeps its upstream style; do not reformat it.
- Documentation lives in `docs/` (Sphinx, built by `.readthedocs.yaml`) and in the README next to each framework. Update it when behavior changes.

## Commit messages

Use the MicroPython convention: a subject of the form `area: Short imperative summary.` of at most 72 characters (for example `tflm: Add model-specific preprocessing hooks.`), a blank line, an optional body explaining why, and a `Signed-off-by` line (`git commit -s`).

## Validation

- Build every framework your change can affect, for example `make CONFIG=Debug FRAMEWORK=<name>` from `cm55_firmware/`, locally or in the toolchain Docker image described in the [README](README.md). CI builds the `deepcraft` and `tflm` frameworks.
- Build the documentation when you change `docs/`.
- Where possible, test on a PSOC™ Edge board and state the board, framework, and versions in the pull request.
- Include a practical test or example when adding or changing behavior.
