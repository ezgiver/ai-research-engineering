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

## Research roadmap

| Challenge | Scope |
| --- | --- |
| [01](https://github.com/ezgiver/ai-research-engineering/issues/1) | GridWorld, tabular Q-learning and reproducible evaluation |
| [02](https://github.com/ezgiver/ai-research-engineering/issues/2) | Neural policies, PyTorch and DQN |
| [03](https://github.com/ezgiver/ai-research-engineering/issues/3) | Policy gradients, actor-critic methods and PPO |
| [04](https://github.com/ezgiver/ai-research-engineering/issues/4) | Concurrent experiments, Trio and profiling |
| [05](https://github.com/ezgiver/ai-research-engineering/issues/5) | Language models, agent environments and evaluation |
| [06](https://github.com/ezgiver/ai-research-engineering/issues/6) | Reward-based language model post-training |
| [07](https://github.com/ezgiver/ai-research-engineering/issues/7) | ML workload profiling and distributed execution |
| [08](https://github.com/ezgiver/ai-research-engineering/issues/8) | Research reproduction and experimental extension |

Each challenge combines theory, implementation and controlled experiments. Future challenges are provisional and will be refined using experimental results.

## Development

Work is tracked in [GitHub Issues](https://github.com/ezgiver/ai-research-engineering/issues). Each experiment should document its hypothesis, configuration, seeds, metrics, findings and limitations.
