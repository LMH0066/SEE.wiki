## Develop environment prepare
```bash
conda create -n scce python=3.8 libffi=3.3
conda activate scce
pip install poetry
poetry install
```

## instruction
### pytest
```bash
poetry run pytest tests/<filename>.py -k <funcname>
```
### tensorboard
```bash
tensorboard --logdir <dirpath>
```
### PyPI
```bash
poetry build
poetry publish
```
### View readthedocs page locally
```bash
poetry run sphinx-autobuild docs/source docs/build/html
```
