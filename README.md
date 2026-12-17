# Deployment of Machine Learning Models

Accompanying repository for the
[Deployment of Machine Learning Models course](https://www.udemy.com/deployment-of-machine-learning-models/?couponCode=TIDREPO).
The examples cover the complete workflow from research and feature engineering
through model packaging, testing, API deployment, and containerization.

## Repository structure

| Directory | Contents |
| --- | --- |
| `section-04-research-and-development` | Jupyter notebooks and feature-engineering utilities for researching and building pipelines |
| `section-05-production-model-package` | A packaged regression model with training, prediction, tests, and tox configuration |
| `section-06-model-serving-api` | FastAPI service for serving a house-price model |
| `section-07-ci-and-publishing` | Model package and API examples for CI and publishing workflows |
| `section-08-deploying-with-containers` | Docker and FastAPI examples for serving a house-price model |
| `packages` | Reusable regression, neural-network, and API package examples |
| `assignment-section-05` | Titanic classification model exercise and package |
| `scripts` | Dataset download and model-publishing helpers |

Not every section is a standalone application. Some directories contain course
progress checkpoints and expect data files or environment variables described
in the course materials.

## Quick start

For the production model package:

```bash
cd section-05-production-model-package
python -m pip install -r requirements/test_requirements.txt
pytest tests
```

For a reproducible environment, type-check, and model training workflow, use tox:

```bash
cd section-05-production-model-package
pip install tox
tox
```

See `assignment-section-05/README.md` for the dataset download and setup
instructions for the Titanic classification exercise.

## Course resources

- [Udemy course](https://www.udemy.com/deployment-of-machine-learning-models/?couponCode=TIDREPO)
- [Course GitHub repositories](https://github.com/solegalli)
