> built 2026-12-24 01:04 UTC from 7f2154b (master) · viable 0.1.3. Details: build_info.json

# index.html.md

# viable

Diagnose source data for sound recognition ML

To install:	`pip install viable`


# api.html.md

# API reference

| [`viable`](_autosummary/viable.html.md#module-viable)   | Diagnose audio and other input data for ML pipelines   |
|-------------------------------------------------------------------------|--------------------------------------------------------|


# _autosummary/viable.html.md

# viable

Diagnose audio and other input data for ML pipelines

```pycon
>>> print('hello')
hello
```

### Modules

| [`diagnosis`](_autosummary/viable.diagnosis.html.md#module-viable.diagnosis)   | Support functions to validate datasets   |
|--------------------------------------------------------------------------------------|------------------------------------------|


# _autosummary/viable.diagnosis.html.md

# viable.diagnosis

Support functions to validate datasets

### Functions

| `annotated`(wf_ref, interval)             |    |
|-------------------------------------------|----|
| `contains_interval`(interval1, interval2) |    |
| `interval_of_wf_ref`()                    |    |


# about-this-build.html.md

# About this build

This documentation was built on **2026-12-24 01:04 UTC** from commit 7f2154b on branch master, for **viable 0.1.3** (from pyproject.toml).

#### NOTE
Nothing suggests a mismatch: the tree was clean at the commit above, and the documented version is the one on PyPI.

## Source

|                     |                                          |
|---------------------|------------------------------------------|
| Commit              | 7f2154b5d86d30e45058675dbc7f5fd6e994f39d |
| Branch              | master                                   |
| Tags at this commit | none                                     |
| Working tree        | clean                                    |
| Remote              | https://github.com/i2mint/viable         |

## Continuous integration

|              |                                                                               |
|--------------|-------------------------------------------------------------------------------|
| Repository   | i2mint/viable                                                                 |
| Run          | 51478686887                                                                   |
| Ref          | refs/heads/master                                                             |
| Event commit | 7f2154b5d86d30e45058675dbc7f5fd6e994f39d (in the history of the built commit) |

## Tools

|          |         |
|----------|---------|
| epythet  | 0.2.32  |
| Sphinx   | 9.1.1   |
| docutils | 0.22.4  |
| Python   | 3.12.16 |

## Configuration as resolved

|               |                                         |
|---------------|-----------------------------------------|
| theme         | auto (Sphinx theme sphinxawesome_theme) |
| accent        | #546000                                 |
| api_generator | autosummary                             |
| ignore        | tests/, scrap/, examples/               |
| agent_outputs | true                                    |
| aggregates    | md                                      |
| ai_artifacts  | true                                    |

## Package on PyPI

Latest release: 0.1.3, the same as the documented version.

## Reproduce

```bash
git clone https://github.com/i2mint/viable && cd viable
git checkout 7f2154b5d86d30e45058675dbc7f5fd6e994f39d
pip install "epythet==0.2.32"
epythet quickstart . --ignore tests/ scrap/ examples/
```

The same data, for machines: build_info.json (schema version 1).


