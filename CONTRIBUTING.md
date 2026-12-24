# Contributing to Noether Labs

Start with a result you can check. Both examples run locally with Python 3.11 and the standard library after cloning.

| Project | First command in the project directory | What to look for |
| --- | --- | --- |
| [ProbeBench](https://github.com/noetherlabs/probebench#contribute) | `python3 scripts/compare_probes.py` | How much worse did the image get while the controller took a measurement? |
| [Noether Twin](https://github.com/noetherlabs/noether-twin#contribute) | `python3 scripts/compare_grids.py` | Does calibration still help when you compare it with a finer grid? |

## Choose a change

A small improvement to an example, a clearer figure or an independent numerical check makes a useful first pull request. For a new algorithm, start with a short proposal in [ProbeBench](https://github.com/noetherlabs/probebench/issues/new/choose) or [Noether Twin](https://github.com/noetherlabs/noether-twin/issues/new/choose). Name the baseline and what would change your mind.

## Submit a pull request

1. Fork the project and create a branch from its default branch. Follow that project's contribution guide.
2. Add a focused test or a reproducible before-and-after example. Keep original results and acquisition records intact.
3. Report the command, revision and outcome. For experiments include units, budgets, failures and cases where the baseline wins.
4. Link the issue or study. Credit the authors of any code or data you reuse and check the project license.

Use synthetic or redistributable public data. Follow the [code of conduct](https://github.com/noetherlabs/.github/blob/main/CODE_OF_CONDUCT.md) and [report sensitive issues privately](https://github.com/noetherlabs/.github/blob/main/SECURITY.md).
