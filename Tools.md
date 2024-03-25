## Poetry

Project dependencies are specified in the `pyproject.toml` file in the root directory of the project.

[Poetry website](https://python-poetry.org/)

Install dependencies:

```shell
$ poetry install
```

Start a Poetry shell:

```shell
$ poetry shell
```

Within the shell PyTest and MyPy can be run accordingly:

```shell
$ mypy -p opensquirrel
```

```shell
$ pytest
```