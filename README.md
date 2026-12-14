# Assignment 03 - AI Content Detector

Student: Yathin Kandakatla (`YathinKandakatla`)

This assignment looks at using different machine learning and deep learning methods to perform AI content detection. The assignment is most relevant to our classes on explainability but also touches on topics in AI ethics, security, and some of sensor-related topics we have discussed in class (understanding how cameras process and effect images in practical settings).

## Python environment

This repository uses [uv](https://docs.astral.sh/uv/getting-started/installation/) for dependency management.

With `uv` installed, run `uv sync` from the repository root to create and populate `.venv`.

The completed analysis is in [assignment/task-01.ipynb](assignment/task-01.ipynb).
To run every cell in a fresh kernel and save the outputs, use:

```bash
uv run jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=900 assignment/task-01.ipynb
```

The first run downloads the public Kaggle archive to `data/kaggle.zip` and
creates an image cache in `data/`. You can also place a manually downloaded
archive at that path before running. Git ignores the entire `data/` directory.

Add any dependencies your work needs with `uv add <package>`. Commit both `pyproject.toml` and `uv.lock` when dependencies change. Do not commit `.venv`.

## License

This repository is provided with an MIT license. See the `LICENSE` file.

## Contributing

Please email Mauro Sanchirico at ms3978@camden.rutgers.edu (academic) or sanchirico.mauro@gmail.com (personal) with questions, comments, bug reports, or suggestions for improvement.

