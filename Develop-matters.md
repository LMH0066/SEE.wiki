## Develop environment prepare
```
conda create -n see python=3.8
conda activate see
pip install poetry
poetry install
```

## instruction
### PyPI
```
poetry build
poetry publish
```
### View readthedocs page locally
```
poetry run sphinx-autobuild docs/source docs/build/html
```
