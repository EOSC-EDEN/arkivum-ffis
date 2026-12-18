# Arkivum File Format Identification Service (FFIS)

Identify file formats using multiple tools and inspect the evidence behind each identification.

- [Documentation site](https://eosc-eden.github.io/arkivum-ffis/)
- [Shared Arkivum EDEN Wrapper documentation](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper)

This repository contains service documentation, not the proprietary Arkivum application source or a standalone distribution.

## Build locally

From the repository root, with Python 3.12 or another compatible Python version:

```bash
python3 -m venv .venv-docs
source .venv-docs/bin/activate
python -m pip install -r docs/requirements.txt
mkdocs serve
```

Run `mkdocs build --strict` before submitting a change. Generated `site/` files must not be committed.

GitHub Pages is published by the documentation workflow once **Settings > Pages > Source > GitHub Actions** is enabled for the repository.
