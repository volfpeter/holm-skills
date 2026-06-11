## Tooling

The project and the virtual environment is managed by `uv`

`mypy` is used for (strict) type checking; `ruff` for linting and formatting; and `pytest` for testing

`poethepoet` tasks are registered in `pyproject.toml` and can be run with `uv run poe <task>` (eg. `mypy`, `lint`, `format`)

## App

It is a SSR app built with `fastapi`, `holm`, `htmy`, `fasthx`, `sqlmodel`, `sqlite`

The frontend uses HTMX for all client-server interactions

After every data mutation, the backend sends server-side HTMX triggers to trigger automatic UI updates, the trigger structure is `<business-object-name>.<create|delete>` or `<business-object-name>.<id>.<update>`
