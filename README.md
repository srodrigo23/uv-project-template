# UV

An extremely fast Python package and project manager, written in Rust.Is an alternative for python venv native method for manage python versions and virtual environmets.

Next it's listed some importants commands:

```shell
uv python list #python's versions available

uv python install 3.xx #install a specific version
uv python install 3.12
uv python install 3.13

uv python list --only-installed #check installed python's versions
```

```shell
uv init $[project-name] --python 3.xx #create new environment with a uv python list --only-installedspecific python version
uv add ipykernel pandas scikit-learn matplotlib # add dependecies

uv run fastapi dev #run project (FastAPI)
```


### uvx
Runs python applications in temporal isolated environments withoput needing to install them globally

### juv
Toolkit for notebooks to create it with a specific python version

```shell
uv tool install juv #install globally

juv init --python=3.xx file.ipynb #create notebook 
juv add analisis.ipynb pandas numpy # add dependencies
juv run analisis.ipynb # launch notebook
```
### Extra tools
You can add any of this tools ([ruff](https://docs.astral.sh/uv), [black](https://black.readthedocs.io/en/stable/), [httpie](https://httpie.io/docs/cli/request-url)) in globally mode or like deve dependencies

```shell
uv tool install $[tool-name] #global unstalation

uv tool install ruff
...

```

### Optional Config
Precommit lets create a hook to launch a command before commit. It's used to run ruff and format python code

You can install this like a dev dependency

```shell
uv add --dev ruff
uv add --dev pre-commit
```

This adds dev dependencies in `pyproject.toml`. After you need to install hooks with

```shell
uv run pre-commit install
```

You need to create `.precommit-config.yaml`
```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.11.13  # most recent version
    hooks:
      - id: ruff           # linter (issues auto fix )
        args: [--fix]
      - id: ruff-format    # formateador (black less)
```

If you download this repo and want to run this you have to run the next:
```shell
uv sync #install all dependencies????
uv run pre-commit install
```

If you want to set ruff rules you have add this code in `pyproject.toml`.:
```toml
[tool.ruff]
indent-width = 2

[tool.ruff.format]
indent-style = "space"
```