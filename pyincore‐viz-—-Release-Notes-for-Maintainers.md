Repo-specific companion to **[Release Process](https://github.com/IN-CORE/IN-CORE/wiki/IN%E2%80%90CORE-Release-Process)**, which has the
branch model, squash rules, CHANGELOG format, semver guide and tagging convention. Read
that first; this page only records what is different here.

| | |
| --- | --- |
| Branches | `develop` (default), `main` |
| Release branch form | ⚠️ **no `release-*` branches exist** — releases have been cut another way |
| Tag form | `v1.12.0`, RC `v1.13.0rc1` |
| Latest release | v1.12.0 |
| Version source of truth | `pyincore_viz/globals.py` → `PACKAGE_VERSION` |
| Published as | conda (`IN-CORE` channel) + PyPI |
| CI publish trigger | GitHub release published |

## Bumping the version

```bash
./version.sh 1.13.0
```

Rewrites `pyincore_viz/globals.py`, `setup.py`, `recipes/meta.yaml`,
`docs/source/conf.py` and the CHANGELOG heading.

## Release candidates

Same tag-driven mechanism as pyincore: `v1.13.0rc1` → Test PyPI + conda `rc` label.

## Before releasing

- Run both test files, as CI does:
  ```bash
  python -m pytest tests/pyincore_viz/test_pyincore_viz.py
  python -m pytest tests/pyincore_viz/test_analysis_viz.py
  ```
- Bump the `pyincore` minimum in `environment.yml` / `requirements.min` if this release
  depends on new pyincore behavior.
