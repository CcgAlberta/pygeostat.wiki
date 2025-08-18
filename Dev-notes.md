If using `uv` to manage dependencies, it will create a section in the `pyproject.toml` when using the `--dev` flag: 

```
[dependency-groups]
dev = [
    "black>=25.1.0",
    "jupyter>=1.1.1",
    "jupyter-client>=8.6.3",
    "mypy>=1.15.0",
    "myst-parser>=4.0.1",
    "nbconvert>=7.16.6",
    "nbformat>=5.10.4",
    "pyevtk>=1.6.0",
    "pytest>=8.3.4",
    "pytest-cov>=6.0.0",
    "ruff>=0.9.6",
    "sphinx>=8.1.3",
    "sphinx-rtd-theme>=3.0.2",
]
```

But, the installation of those dev dependencies failed when trying to install from the ci process.

A structure it was working to install the different dependencies is:

```
dependencies = [
    "pandas>=2.0.0",
    "scipy>=1.10.0",
    "scikit-learn>=1.3.0",
    "statsmodels>=0.14.0",
    "matplotlib>=3.7.0",
    "numba>=0.57.0",
    "h5py>=3.9.0",
    "pillow>=10.0.0",
    "tqdm>=4.65.0",
    "pyperclip>=1.8.2",
    "probscale>=0.2.5",
    "numpy>=2.1.3",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.4.0",
    "pytest-cov>=4.1.0",
    "black>=23.0.0",
    "ruff>=0.1.0",
    "mypy>=1.5.0",
    "pyevtk>=1.5.0",
]

docs = [
    "sphinx>=7.0.0",
    "sphinx-rtd-theme>=1.3.0",
    "nbformat>=5.9.0",
    "nbconvert>=7.8.0",
    "jupyter-client>=8.3.0",
    "jupyter>=1.0.0",
    "myst-parser>=2.0.0",
]
```

## Using only `pyproject.toml`

If the `pyproject.toml` contains the list of dependencies without any specification for a tool (such as poetry)
it will be possible to install the dependencies with `pip`. This means, that there is no need to keep the
`requirements.txt` 

There is a [a good blogpost about it](https://medium.com/@devsjc/the-complete-guide-to-pyproject-toml-replace-setup-py-and-requirements-txt-553f899dc267)


## For the changelog

https://keepachangelog.com/en/1.1.0/