# Changelog

## 1.0.0

- First release.
- Run File, Run Project, Run Tests and Run Current Test File.
- Create Virtual Environment, Install Requirements and Install Project in Editable Mode.
- uv and Poetry projects: the commands pick `uv run` or `poetry run` from `uv.lock` or
  `poetry.lock`, plus Sync Environment with uv, Add Packages with uv and Install with Poetry.
- Conda environment setting, used through `conda run`.
- Run Notebook for `.ipynb` files.
- Test runner setting, traceback locations and snippets for a main guard, a dataclass and an
  argparse script.
