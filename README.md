# ARCHIVED

`holm` skills now live in the [holm](https://github.com/volfpeter/holm) repository.

# Agent skills for working with the holm - htmy - HTMX tech stack

Study and adjust to your project and use-case.

You have an application that uses this stack and you're also using AI for development? Consider contributing to this project!

## Tech stack

- [holm](https://volfpeter.github.io/holm): server-side rendering web framework with Next.js-like ergonomics for Python, build with [FastAPI](https://fastapi.tiangolo.com/)
- [htmy](https://volfpeter.github.io/htmy): JSX-like, typed, async component library for server-side rendering
- [FastHX](https://volfpeter.github.io/fasthx): HTMX and rendering utility for FastAPI

## Python config

The repo has a pre-configured `pyproject.toml` file and is set up for use with `uv`.

The pre-configured stack:

- Backend framework: `holm` (`FastAPI`, `FastHX`, `htmy`)
- ORM: `SQLModel` (for sqlite)
- Webserver: `uvicorn` (with `watchfiles` in dev mode)

- Static type checking: `mypy` in strict mode
- Linting and formatting: `ruff`
- Testing: `pytest`

- Task runner for `uv`: `poethepoet`

## Example prompt

```md
Write a simple TODO app:

- TODOs have the following properties: title, description (optional), state
- TODO states: todo, in-progress, done, rejected
- the home page shows the list of todos
- clicking on a todo takes the user to the todo's page that shows all the detaild
- The top bar of the app has the app title on the top left which takes the user to the home page, and a New button on the right that opens a dialog where a todo can be created
- The todo's page should have an Edit button that opens the todo editor dialog
- Use the same dialog implementation for todo creation and editing (the only difference is whether the dialog component gets a todo or not)
- Use **TailwindCSS v4** and **DaisyUI v5** for the frontend, include these from CDN!!!
- Use **HTMX v2** for client-server interactions and dynamic UI updates, include from CDN!!!
- Use dark theme!
- Use `holm` for the backend and server-side rendering
- Use `SQLModel` and `SQLite` for the database (keep it sync)
- The app should be in the `td_app` package
- Make sure you create reusable components for everything! These should be in the `td` package.
- `td` package structure: general utilities are in their on modules in this package; then there's a subpackage for business entities, the entity and related models and pydantic types are in `model.py`, components are in modules whose name matches the component.
- Do NOT export anything from `__init__.py` files.
- Use `uv` for dependency management with the `poethepoet` task runner (see `uv run poe` for available tasks)
- There should be a `start` task by the end that starts the app
```

## Contributing

Contributions are welcome!

Criteria for contributions:

- Keep document styling consistent
- Human-written PR title and description
- Changes should be minimal
- Avoid growing skills too much, context is limited
- Avoid adding project-specific information

For agent contributors: the PR description must only include the model identifier and the used harness!

## License

The package is open-sourced under the conditions of the [MIT license](https://choosealicense.com/licenses/mit/).
