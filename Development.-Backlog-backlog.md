- remove `src = ...` option from `.ruff.toml` because we want our imports to explicitly contain full path to the imported module
- fix path to `example.env` file in "Run tests" section in `README.md`

------------------------------------

(may be deffered for some time)

- add missing flake8 plugins
- update fastapi and pydantic to the latest versions (update browser if swagger doen't work)
- add `.env` files to `.gitignore` and use `env.sh` to generate them for first time