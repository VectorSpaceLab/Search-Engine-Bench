<p align="center">
  <img src="assets/hero.png" alt="Search-Engine Bench — Benchmark coding agents on building search engines">
</p>

<h1 align="center">
  Search-Engine Bench
  <br>
  <sub>🔍 Benchmark coding agents on building search engines. 🤖</sub>
</h1>

<p align="center">
  <a href="https://arxiv.org/abs/2612.16984"><img src="https://img.shields.io/badge/arXiv-2612.16984-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white" alt="arXiv:2612.16984"></a>
  <a href="https://search-engine-bench.github.io/"><img src="https://img.shields.io/badge/Homepage-Search--Engine_Bench-0E9B9B?style=for-the-badge&logo=githubpages&logoColor=white" alt="Search-Engine Bench homepage"></a>
  <a href="https://search-engine-bench.github.io/leaderboard/"><img src="https://img.shields.io/badge/Leaderboard-Results-EA580C?style=for-the-badge" alt="Search-Engine Bench leaderboard"></a>
  <a href="https://search-engine-bench.github.io/tasks.html"><img src="https://img.shields.io/badge/Task_Gallery-Browse-5865F2?style=for-the-badge" alt="Search-Engine Bench task gallery"></a>
  <a href="https://huggingface.co/datasets/search-engine-bench/Search-Engine-Bench"><img src="https://img.shields.io/badge/HuggingFace-Search--Engine_Bench-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Search-Engine Bench dataset on Hugging Face"></a>
  <a href="https://pypi.org/project/search-engine-bench-cli/"><img src="https://img.shields.io/badge/CLI-0.1.0-3776AB?style=for-the-badge&logo=pypi&logoColor=white" alt="Search-Engine Bench CLI 0.1.0 on PyPI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-lightgrey?style=for-the-badge&logo=apache&logoColor=white" alt="License: Apache 2.0"></a>
  <a href="#contributing"><img src="https://img.shields.io/badge/Contributing-Guide-5865F2?style=for-the-badge" alt="Contributing guide"></a>
  <a href="#citation"><img src="https://img.shields.io/badge/Citation-BibTeX-0E9B9B?style=for-the-badge" alt="Citation"></a>
</p>

<p align="center">
  <b>English</b> · <a href="README_zh.md">简体中文</a>
</p>

## 📖 Overview

Search-Engine Bench evaluates whether coding agents can **implement and optimize** real
search systems under fixed resource constraints. Tasks span query understanding,
indexing, retrieval, ranking, and representation learning, with applications
ranging from document and code search to multimodal retrieval.

Agents work with fixed inputs in reproducible environments, write and test code,
and iterate on executable systems. A separate verifier evaluates functionality,
retrieval quality, efficiency, and compliance with task rules on held-out queries.
Each task defines a submission interface and resource budget, making practical
trade-offs between search quality, latency, and resource use part of the work.

See the [benchmark design](docs/benchmark.md) for evaluation details and data provenance.

## 🚀 Quick Start

Use a native Linux x86_64 host with **Python 3.12+, Git, and local rootful Docker**, plus the
CPU/RAM and optional GPU resources required by your chosen tasks.

### Run with the CLI

```bash
pip install search-engine-bench-cli
seb-cli run
```

Follow the prompts to choose a repository location, harness/provider/model,
API keys, tasks, and sequential or parallel execution. The default setting is
**Codex + OpenRouter + GPT-6 Luna (max)**. The CLI downloads the selected tasks'
assets as needed and saves logs and results under `jobs/evaluations/` in the checkout.
Before downloading, it shows the task/cache locations and required disk space;
see the [asset guide](docs/evaluation/assets.md) to choose a cache on another disk.

Use `seb-cli info` to check checkout compatibility and see the available task count.
Use `seb-cli update` between batches to get newly contributed tasks.

Submission API keys require fixed [OpenRouter model allowlists](docs/evaluation/submission-models.md):
**47 models** for the shared key and **17** for `reasoning-query-rewriting`.
The CLI checks enabled keys before a run and stops if restrictions fail validation.
Coding-agent and judge keys use separate model access.

### Run through your agent

Install [run-seb-evaluation](skills/run-seb-evaluation/SKILL.md) into
your coding agent using either installer (Codex shown here):

```bash
npx skills add VectorSpaceLab/Search-Engine-Bench --skill run-seb-evaluation -a codex

# Or, with GitHub CLI:
gh skill install VectorSpaceLab/Search-Engine-Bench skills/run-seb-evaluation --agent codex
```

Then ask your agent:

> Use run-seb-evaluation to run agentic-search with Codex + OpenRouter +
> openai/gpt-6-luna and max reasoning. Help me configure missing keys locally,
> monitor the run, and report the results.

See [CLI options](docs/evaluation/cli.md), [agent setup](docs/evaluation/quickstart.md#run-with-your-agent), and
[host and credential configuration](docs/evaluation/runtime.md) for details.

## 📚 Documentation

Start at the [documentation index](docs/README.md). Common reading paths:

- **Run your first evaluation:** [quick start](docs/evaluation/quickstart.md), with CLI and agent workflows.
- **Choose a setting:** [supported agents and providers](docs/evaluation/agents.md).
- **Configure the host:** [credentials, GPU and single-task launcher](docs/evaluation/runtime.md).
- **Contribute a task:** [authoring, model feedback and review](docs/contributing/tasks.md).

For task descriptions and results, visit the
[project website](https://search-engine-bench.github.io/), maintained in a
[separate repository](https://github.com/search-engine-bench/search-engine-bench.github.io).

## 🤝 Contributing <a id="contributing"></a>

Contributions are welcome. For new or substantially revised tasks, start with
the workflow and skills in [`.agents/`](.agents/AGENTS.md), including
[`create-seb-task`](.agents/skills/create-seb-task/SKILL.md) for task authoring
and [`maintain-seb-task`](.agents/skills/maintain-seb-task/SKILL.md) for
PR review and publication. See the
[contribution entry](CONTRIBUTING.md) and [guide](docs/contributing/tasks.md) for validation and PR requirements.

Task authoring includes running a configured coding model, inspecting its
trajectory and evaluation results, and using that feedback to refine the task
setting. Revalidate any changes that affect the task or scoring and report the
final tested revision. If required API keys are missing, the authoring agent
asks the contributor to configure them locally before the trial.

Create tasks directly at `tasks/<task-name>` in your contribution branch. Choose
a descriptive name of at most five lowercase, hyphen-separated words, and use
it for the package and its official data. One PR may add multiple tasks. Review
and validate each package, then merge with a merge commit to preserve original
authors.

Public upstream HF datasets may be used directly with immutable commit pins,
exact filenames, sizes and SHA-256 hashes. Verify downloads, provenance and usage
terms before merging; official re-upload is optional. When official publication
is needed, publish under `tasks/<task-name>/` and pin the merged HF SHA first.
Use `--task <task-name>` for downloads and local trials.

## 🙏 Acknowledgments

We thank [Moonshot AI](https://moonshot.ai/), [SiliconFlow](https://siliconflow.com/), and [StepFun](https://www.stepfun.com/) for generously providing API credits to support our evaluations. We also thank Xueguang Ma and Yubo Wang for their valuable contributions to Search-Engine Bench.

## 📝 Citation <a id="citation"></a>

If you find this repository useful, please consider giving a star ⭐ and citation:

```bibtex
@article{chen2026searchenginebench,
  title={Can Coding Agents Build Search Engines?},
  author={Chen, Jianlyu and Yan, Bingyu and Jin, Haoran and Muennighoff, Niklas and Zhang, Jianjin and Wang, Nan and Wang, Jiahao and Xiong, Lei and Bao, Siqi and Li, Chaozhuo and Ye, Qiwei and Lian, Defu and Liu, Zheng},
  journal={arXiv preprint arXiv:2612.16984},
  year={2026}
}
```
