This guide covers getting a local development environment running, and running the tests, for every repository in the IN-CORE platform. It is the mechanical companion to [CONTRIBUTING.md](https://github.com/IN-CORE/IN-CORE/blob/main/CONTRIBUTING.md), which covers the process side ([GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow), branch naming, PR review, CLA).

Each repository section has the same five parts:

1. **Prerequisites**: runtimes and services you need before you start
2. **Setup**: from a clean clone
3. **Run it**: how to start the component locally
4. **Test it**: how to run the test suite
5. **After a dependency change**: what to regenerate, and what to commit

## Contents

- [Getting the source](#getting-the-source)
- [Shared prerequisites](#shared-prerequisites)
- [IN-CORE account and tokens](#in-core-account-and-tokens)
- Python libraries: [pyincore](https://github.com/IN-CORE/pyincore) · [pyincore-viz](https://github.com/IN-CORE/pyincore-viz) · [pyincore-data](https://github.com/IN-CORE/pyincore-data) · [pyincore-incubator](https://github.com/IN-CORE/pyincore-incubator)
- Python based services: [incore-auth](https://github.com/IN-CORE/incore-auth) · [plotting-service](https://github.com/IN-CORE/plotting-service) · [maestro-service](https://github.com/IN-CORE/maestro-service)
- Java based services: [incore-services](https://github.com/IN-CORE/incore-services)
- JavaScript/TypeScript based user interface: [incore-ui](https://github.com/IN-CORE/incore-ui) · [incore-studio](https://github.com/IN-CORE/incore-studio)
- Docs and infrastructure: [incore-docs](https://github.com/IN-CORE/incore-docs) · [incore-helm](https://github.com/IN-CORE/incore-helm) · [incore-lab](https://github.com/IN-CORE/incore-lab)

---

## Getting the source

This repository is a superproject that tracks several of the component repositories as git submodules. 

```bash
git clone --recurse-submodules https://github.com/IN-CORE/IN-CORE.git
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

12 repositories are tracked here as submodules: `incore-auth`, `incore-docs`, `incore-helm`, `incore-lab`, `incore-services`, `incore-studio`, `incore-ui`, `plotting-service`, `pyincore`, `pyincore-data`, `pyincore-incubator`, `pyincore-viz`. 

`maestro-service` is part of the platform but is **not** a submodule of this repository, and must be cloned separately:

```bash
git clone https://github.com/IN-CORE/maestro-service.git
```

All repositories use [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow): branch from `develop`, PR back into `develop`. The exception is this superproject, which currently has only `main`. Only admins can make contributions directly to the superproject. See also [CONTRIBUTING.md](CONTRIBUTING.md#workflow).

## Shared prerequisites

**You will not need all of these. Install what the repositories you are working on ask for.**


| Tool                                                                                                                                                                                            | Used by                                                                    | Notes                                                                                                                                                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html)** or **[micromamba](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html)** | all Python repos                                                           | conda is the officially supported installation path for the pyincore family. CI uses micromamba. [mamba](https://mamba.readthedocs.io/en/latest/installation/mamba-installation.html) is a drop-in faster replacement for conda if you prefer it. |
| **Python 3.11+**                                                                                                                                                                                | `pyincore, pyincore-viz, pyincore-data`                                    | `pyincore` sets `python_requires=">=3.11"`; CI tests 3.11, 3.12, 3.13.                                                                                                                                                                            |
| **Python 3.9**                                                                                                                                                                                  | `pyincore-incubator`, `maestro-service`                                    | Older pins; see [Known problems](#known-problems).                                                                                                                                                                                                |
| **GDAL C library**                                                                                                                                                                              | `pyincore`, `pyincore-viz`, `pyincore-incubator`                           | Only needed for the (unsupported) pip install path. On Ubuntu: `gdal-bin`, `libgdal-dev`. Conda pulls this in for you.                                                                                                                            |
| **Ipopt**                                                                                                                                                                                       | `pyincore`                                                                 | Required by the CGE analyses. Comes from the `ipopt>=3.11` conda dependency.                                                                                                                                                                      |
| **pre-commit**                                                                                                                                                                                  | `pyincore`, `pyincore-viz`, `pyincore-data`, `pyincore-incubator`          | `brew install pre-commit` or `pip install pre-commit`.                                                                                                                                                                                            |
| **JDK 11**                                                                                                                                                                                      | `incore-services`                                                          | CI uses Zulu 11. The Gradle build sets source/target compatibility to 11.                                                                                                                                                                         |
| **Node 18+**                                                                                                                                                                                    | `incore-studio`                                                            | `engines` requires node >= 16; CI builds on 18.                                                                                                                                                                                                   |
| **Node 12–14**                                                                                                                                                                                  | `incore-ui`                                                                | CI builds on 12 and 14 only; see [Known problems](#known-problems).                                                                                                                                                                               |
| **Poetry**                                                                                                                                                                                      | `maestro-service`                                                          | `pip install poetry`                                                                                                                                                                                                                              |
| **Docker**                                                                                                                                                                                      | every repo                                                                 | Every component ships a Dockerfile; several are easiest to run this way.                                                                                                                                                                          |
| **MongoDB**                                                                                                                                                                                     | `incore-services`, `incore-auth`                                           |                                                                                                                                                                                                                                                   |
| **PostgreSQL**                                                                                                                                                                                  | `maestro-service`, `incore-services` (GeoServer-backed dataset publishing) |                                                                                                                                                                                                                                                   |
| **Helm 3 + a Kubernetes cluster**                                                                                                                                                               | `incore-helm`                                                              |                                                                                                                                                                                                                                                   |


## IN-CORE account and tokens

Most of the Python repositories talk to the IN-CORE web services, and their tests authenticate against the **dev** deployment.

1. Create an IN-CORE account: [https://tools.in-core.org/](https://tools.in-core.org/) (sign-up link can also be found in [CONTRIBUTING.md](CONTRIBUTING.md#upload-data)).
2. `pyincore` caches tokens under `~/.incore/`. `IncoreClient` creates this directory on first use and writes one token file per service URL.
3. `pyincore`'s test suite does **not** use the cache. `tests/conftest.py` reads `tests/pyincore/.incorepw`, a two-line file containing a JWT and the key to decode it, and uses the credentials inside to log into `INCORE_API_DEV_URL`. In CI this file is written from the `PYTEST_USER_TOKEN` secret. Ask in the `#in-core-dev-team` Slack channel for the equivalent for local runs. **Do not commit this file.**

---

## pyincore-viz

Visualization utilities for `pyincore`.

### 1. Prerequisites

[conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html), GDAL, pre-commit. On macOS, add `backend : Agg` to `~/.matplotlib/matplotlibrc` if matplotlib fails to import (see the repository README).

This is the developer setup. End users install with `conda install -c in-core pyincore-viz`.

### 2. Setup

```bash
cd pyincore-viz
conda env create -f environment.yml
conda activate pyincore_viz
pip install -e .
pre-commit install
```

After local library changes, reinstall with `pip install -e .`.

### 3. Run it

Library only; import `pyincore_viz` from a notebook or script.

### 4. Test it

These are real pytest tests (`def test_*` with `@pytest.fixture`). CI (`.github/workflows/pytest.yaml`) runs them separately:

```bash
python -m pytest tests/pyincore_viz/test_pyincore_viz.py
python -m pytest tests/pyincore_viz/test_analysis_viz.py
```

Put credentials in `tests/pyincore_viz/.incorepw` the same way as for `pyincore`.

### 5. After a dependency change

Same as [pyincore](#5-after-a-dependency-change): edit `requirements.min`, run `./requirements.sh`, then `conda env update -f environment.yml --prune` and `pip install -e .` before re-running tests. Commit the regenerated `requirements.txt`, `environment.yml`, `versions.md`, `recipes/meta.yaml` and `setup.py`.