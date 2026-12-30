# AI Research Engineering

An experimental reinforcement learning and ML systems project focused on agent training, evaluation, reproducibility, and performance.

## Status

Initial development. The first milestone compares a random policy with tabular Q-learning in a small deterministic GridWorld environment.

## Getting started

Requires Python 3.11 or newer.

```bash
git clone https://github.com/ezgiver/ai-research-engineering.git
cd ai-research-engineering
python -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
```

On Windows, activate the environment with `.venv\Scripts\activate`.

Implementation, test and experiment commands will be documented as they become available.

## Repository layout

```text
src/agentlab/    Python package
tests/           Automated tests (planned)
experiments/     Reproducible experiments (planned)
results/         Selected metrics, plots and research reports (planned)
```

## Roadmap

| Milestone | Scope |
| --- | --- |
| 1 | GridWorld, random baseline, tabular Q-learning, reproducible evaluation |
| 2 | Neural policies, PyTorch, DQN and experience replay |
| 3 | Concurrent experiment execution with Trio and performance profiling |
| 4 | Language-model agent environments and isolated execution |
| 5 | Reward-based language-model post-training and evaluation |
| 6 | Distributed ML workloads and scaling experiments |

Later milestones are provisional and will be refined using experimental results.

## Development

Work is tracked in [GitHub Issues](https://github.com/ezgiver/ai-research-engineering/issues). Each experiment should document its hypothesis, configuration, seeds, metrics, findings and limitations.
