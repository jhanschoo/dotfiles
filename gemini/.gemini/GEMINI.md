# Agent Instructions

## Git commit format

- All commits made should follow the Conventional Commits 1.0.0 specification.

## Git force push

- DO NOT ever do a force push with the `--force` flag. When the user requests a force push, you may use `--force-with-lease`, and only if the request is a reasonable one.

## Python Interpreter Execution

- If no Python interpreter is found, proactively attempt to activate the project's virtual environment (such as `.venv` or `venv`) and then try running the command again.

