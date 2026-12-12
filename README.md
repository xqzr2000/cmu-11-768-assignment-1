# CMU 11-768 Assignment 1 · A reusable Docker sandbox for AI agents

I’m a data science student at Pitt. This is my non-credit adaptation of [CMU’s assignment](https://github.com/cmu-agents/assignment-1/blob/main/ASSIGNMENT.md).

I built [`agent-sandbox-runtime`](packages/agent-sandbox-runtime/), a Python package that runs agent commands in disposable Docker containers. A coding agent used it to repair a chess app. A second agent played on the repaired server. In [Assignment 2](https://github.com/xqzr2000/cmu-11-768-assignment-2), I reused the package to run chart scripts against data files.

**[Read the project walkthrough](notebooks/CMU_11_768_Assignment_1_Project_Walkthrough.ipynb)** · [Open in Colab](https://colab.research.google.com/github/xqzr2000/cmu-11-768-assignment-1/blob/main/notebooks/CMU_11_768_Assignment_1_Project_Walkthrough.ipynb)

The walkthrough starts with what I built, the shared agent loop and the sandbox. It then follows the chess bug from reproduction to an independently graded agent fix, covers the two harness decisions I measured and explains what I tried that didn’t stick. Hands-on exercises come at the end. You can read the saved outputs on GitHub or run everything on a CPU without Docker or API keys.

## How the agents use ReAct

This assignment builds on Yao et al.’s paper [*ReAct: Synergizing Reasoning and Acting in Language Models*](https://arxiv.org/abs/2210.03629). The model reasons about what to try, asks the harness to run a tool and uses the result, called an *observation*, to decide what to do next.

I used the same [`Agent.run()` loop](src/assignment/agent/base.py#L548-L577) for both agents. Each result informs the next decision until the agent finishes or reaches its step limit.

```mermaid
flowchart LR
    R["Reason<br/>Choose the next action"]
    R -->|CodeAgent| C["Act<br/>Run a command"]
    R -->|ChessAgent| M["Act<br/>Play a move"]
    C --> O["Observe<br/>Output and exit code"]
    M --> B["Observe<br/>Board and game status"]
    O --> R
    B --> R
```

In the [chess app repair](tasks/chess-terminal-move/problem_statement.md), the coding agent reproduced a server error after checkmate. It found that the app still asked Black to move after White had won, added a check for a finished game and tested that Black still replied during ordinary play.

## How the sandbox fits

The Python process on the host calls the model and records each action and result. Docker runs the task commands. I replaced the course’s managed Modal environment with a Docker adapter so I could control image builds, timeouts, port mappings and cleanup in GitHub Codespaces.

```text
A1   CodeAgent  ─── Environment ──────┐
     ChessAgent ─── ChessSandbox ─────┼── Sandbox ── disposable Docker container per run
A2   Chart runner ────────────────────┘
```

| Component | Responsibility |
| --- | --- |
| [Shared agent loop](src/assignment/agent/base.py) | Sends the task and observations to the model, dispatches tool calls and saves the interaction history. |
| [Environment](src/assignment/env.py) and [ChessSandbox](src/assignment/chess_sandbox.py) | Adapt the runtime to the assignment. ChessSandbox starts the app and exposes its HTTP API on a loopback port. |
| [Sandbox](packages/agent-sandbox-runtime/src/agent_sandbox_runtime/sandbox.py) | Starts a container, limits resources and runtime, returns command output and exit status, and removes the container on exit. |
| [Patch grader](src/assignment/eval/harness.py) | Applies the proposed fix and public tests in a fresh test environment. No model call is needed to grade a patch. |

**Reuse in A2.** The [A2 dependency file](https://github.com/xqzr2000/cmu-11-768-assignment-2/blob/main/pyproject.toml#L8) pins the runtime to a Git commit. Its [chart runner](https://github.com/xqzr2000/cmu-11-768-assignment-2/blob/main/workflow/sandbox_generate.py#L103-L142) imports `Sandbox` directly, copies in data, runs the plotting code with networking disabled and retrieves the figure. A2 supplies its own agent loop and evaluator.

## What I tried that didn’t stick

The Docker adaptation stayed because it removed an outside dependency. Each alternative I tried added one.

| Tried | What happened | Why I stopped |
| --- | --- | --- |
| [Codex CLI](docs/Codex-CLI-Exploration.md) as a third coding agent | After three paid runs, one six-line patch passed 4/4 independent checks. | Codex’s inner sandbox couldn’t run inside my locked-down container. The only working mode gave it full access in a networked container that held an API key. |
| [Google’s Harness²](docs/Learning-Progress.md) for automatic harness edits | I read the code and started the setup. | Real runs needed a billed Google Cloud project and Tencent’s WorkBuddy benchmark. I kept its Propose → Probe → Compose method as a manual loop for the logger repair. |
| [OpenCode’s free tier](docs/Coding-Agent-Comparison.md) as a comparison agent | Its free model helped repair the logger, then hit “Free usage limit reached” on every comparison trial. | A free quota can’t support a fair trial count, and I didn’t want to pay for a subscription just for the comparison. |

The [walkthrough’s §7](notebooks/CMU_11_768_Assignment_1_Project_Walkthrough.ipynb) compares the three with the Docker sandbox in more detail.

## Quickstart

### Run the tests without Docker or a model key

Use Python 3.12, Git and [uv](https://docs.astral.sh/uv/getting-started/installation/). From a local terminal, run the following commands. In a Codespace, start at `uv sync --locked` in the repository root.

```bash
git clone https://github.com/xqzr2000/cmu-11-768-assignment-1.git
cd cmu-11-768-assignment-1
uv sync --locked
uv run --locked pytest
```

The [uv workspace](pyproject.toml) installs both packages. The default test selection covers both and skips Docker integration tests. You can also run it with `make test`.

### Verify Docker without a model key

Use a running Docker daemon, Bash and Make, or choose **Code → Codespaces → Create codespace on main**. The [dev container](.devcontainer/devcontainer.json) includes Docker and runs `make setup` on creation.

```bash
make setup
make sandbox-doctor
make sandbox-smoke
make test-docker
```

Setup fetches the [pinned chess app](tasks/chess-terminal-move/task.json) into `chess_app/` and verifies its revision. The smoke test prints `sandbox ready` from a temporary container. Integration tests may download or build images. [GitHub Actions](.github/workflows/tests.yml) runs both test groups.

### Run an agent

[Follow the reproduction guide](docs/Reproduction.md) to configure a provider, generate a patch, grade it and use it for chess. Live model requests can incur charges. You can also [try the sandbox directly](docs/Reproduction.md#use-the-runtime-from-python) without a model key.

## Experiments and evidence

| Experiment | Recorded result | Reproduce |
| --- | --- | --- |
| [Chess app repair](docs/Coding-Agent-Comparison.md) | The agent produced a patch in 13 model steps. It passed the bug test and all nine regression checks. Two further trials also passed. | [Generate and grade a patch](docs/Reproduction.md#repair-the-chess-app) |
| [Context compaction on Django](docs/reports/token-usage-analysis.md) | Both patches passed. Summarizing older steps cut total tokens by 24.7% but increased uncached input 2.6×. | [Compare two runs](docs/Reproduction.md#compare-context-settings) |
| [Chess observations](docs/reports/observation-experiment.md) | With legal moves listed, gpt-5-mini’s rejected calls went from 3/15 to 0/15. DeepSeek had zero rejections in both runs. No full game finished. | [Compare board views](docs/Reproduction.md#compare-board-views) |
| [Repairing the logger](tasks/chess-trajectory-logging/experiment-records/SESSION_NOTES.md) | After feedback, OpenCode’s revised patch preserved complete tool replies and passed 3/3 targeted tests, up from 2/3. | [Inspect the records](tasks/chess-trajectory-logging/experiment-records/) |

The repository includes reports and selected experiment records. The original agent patches and full trajectories under `artifacts/` are Git-ignored. The walkthrough reconstructs the documented repair so readers can test it locally.

[Engineering history](docs/Learning-Progress.md) · [A2 · Evaluate agent outputs](https://github.com/xqzr2000/cmu-11-768-assignment-2) · [A3 · Train agents with reinforcement learning](https://github.com/xqzr2000/cmu-11-768-assignment-3)
