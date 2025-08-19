## uv

Project dependencies are specified in the `pyproject.toml` file in the root directory of the project.

[uv website](https://docs.astral.sh/[uv](https://docs.astral.sh/uv/)/)

Install dependencies:

```shell
$ uv sync
```

PyTest, MyPy and ruff can be run using `tox`,

```
tox
```

They can also be ran indivually,

```
tox -e type
tox -e lint
tox -e test
tox -e fix
``` 
