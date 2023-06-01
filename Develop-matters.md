## Develop environment prepare
1. conda create -n see python=3.8
2. conda activate see
3. pip install poetry
4. poetry install

## View readthedocs page locally
poetry run sphinx-autobuild docs/source docs/build/html