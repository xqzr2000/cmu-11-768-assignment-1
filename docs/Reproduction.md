# Reproduce the agent experiments

[Project overview and setup](../README.md#quickstart) · [Walkthrough with saved outputs](../notebooks/CMU_11_768_Assignment_1_Project_Walkthrough.ipynb) · [Make targets](../Makefile)

Run the commands from the repository root in Bash. Complete the [Docker checks](../README.md#verify-docker-without-a-model-key) before starting live agents. You can try the runtime and preview a trial plan without making model requests.

| Goal | Start here | Requirements |
| --- | --- | --- |
| Test the runtime in isolation | [Python example](#use-the-runtime-from-python) | Docker |
| Inspect a planned experiment | [Dry run](#preview-a-trial-plan) | Git and the Python workspace |
| Generate a chess app fix | [Provider setup](#configure-a-provider), then [repair](#repair-the-chess-app) | Docker and a hosted model |
| Test a patch you already have | [Independent grading](#grade-an-existing-patch) | Docker and a patch |
| Repeat the Django comparison | [Context settings](#compare-context-settings) | Docker and a hosted model |
| Play or compare board views | [Chess runs](#play-on-the-repaired-app) | Docker, a hosted model and a passing patch |

## Use the runtime from Python

The [runtime package](../packages/agent-sandbox-runtime/) depends on the Docker CLI and daemon. The package itself has no third-party Python dependencies. This example runs the container with networking disabled. Docker may need to pull the image first.

```bash
uv run --locked python - <<'PY'
from agent_sandbox_runtime import Sandbox

with Sandbox("python:3.12-slim", network="none", deployment_timeout=60) as box:
    result = box.execute(["python", "-c", "print(2 + 2)"], shell=False, timeout=10)
    print(result["returncode"], result["stdout"].strip())
PY
```

Expect `0 4`. The first value is the exit code. The second is the program’s output. The context manager removes the container on exit. The ten-second command timeout and sixty-second container lifetime control different things. Files persist between commands in the same container.

A1’s [`Environment` adapter](../src/assignment/env.py) adds working-directory and environment defaults, including the `testbed` Conda environment for SWE-bench. For example, in a Python session started with `uv run python` you can use the same interface the coding agent uses.

```python
from assignment.env import Environment

with Environment(image="python:3.12-slim", cwd="/") as env:
    result = env.execute("python -c 'print(2 + 2)'")
    print(result["returncode"], result["stdout"].strip())
```

**Isolation limits.** The [runtime](../packages/agent-sandbox-runtime/src/agent_sandbox_runtime/sandbox.py) limits CPU, memory, process count and lifetime. It drops Linux capabilities and publishes requested ports on loopback. Its default network is `bridge`. The host calls the model, and the task container gets no host directory or Docker socket mount. Use this setup for controlled experiments. Hostile multi-tenant workloads require stronger isolation.

## Preview a trial plan

```bash
uv run --locked python scripts/run_chess_experiment.py \
  --experiment-id preview --model gpt-5-mini \
  --trials 3 --step-limit 3 --unpatched --dry-run
```

This prints the source revision, settings and planned file paths without starting Docker or calling the model. It mirrors the shape of the [three-trial baseline](../experiments/eval-harness/baseline-003.json), which used the original app. The batch runner supports live execution only on the unpatched app. Use the [single-game runner](#play-on-the-repaired-app) for the repaired app.

## Configure a provider

**Cost and data.** Live agents consume provider tokens. Check prices and model availability before running them. Codespaces also meters compute. Keep secrets out of prompts, notebooks, commands saved to shell history and committed logs.

1. In GitHub **Settings → Codespaces → Secrets**, authorize `DEEPSEEK_API_KEY` for the DeepSeek runs or `OPENAI_API_KEY` for the OpenAI runs. Restart an existing Codespace after adding secrets. Locally, supply the same environment variables through your secret manager.
2. The [dev container setup](../.devcontainer/post-create.sh) creates an ignored `.env` from [the example](../.env.example) when one is absent. Exported variables take precedence. Check the selected endpoint and model if a run uses unexpected defaults.
3. Define the relevant Bash helpers in each new terminal. Each helper selects the service for just one command.

```bash
with_deepseek() {
  OPENAI_BASE_URL=https://api.deepseek.com \
  OPENAI_API_KEY="${DEEPSEEK_API_KEY:?Set DEEPSEEK_API_KEY}" \
  OPENAI_MODEL=deepseek-flash "$@"
}

with_openai() {
  OPENAI_BASE_URL=https://api.openai.com/v1 \
  OPENAI_API_KEY="${OPENAI_API_KEY:?Set OPENAI_API_KEY}" \
  OPENAI_MODEL=gpt-5-mini "$@"
}
```

Run `with_deepseek make doctor` or `with_openai make doctor` for the provider you selected. [The doctor](../src/assignment/doctor.py) checks the pinned checkout and Docker, then queries the provider’s model list to verify access. `make sandbox-doctor` checks Docker alone.

The recorded runs used DeepSeek-V4.1-Flash via `deepseek-flash` and OpenAI’s `gpt-5-mini`. These replaced the course endpoint and GPT-OSS-120b comparison. The aliases and serving conditions can change over time.

**Before each run**, check the output paths. The examples below assume a fresh `artifacts/` directory. Back up any prior outputs you want to keep before reusing default names. The directory is Git-ignored. Keep the command, Git revision, model and settings with your results. A live run may produce different steps, patches and token counts.

## Repair the chess app

The [ticket](../tasks/chess-terminal-move/problem_statement.md) describes HTTP 500 after a game-ending move. Run the coding agent against the clean checkout prepared by `make setup`.

```bash
with_deepseek make run-code-agent
```

A successful submission writes `artifacts/fix.patch` and `artifacts/part1-trajectory.json`. For a shorter trial, set `STEPS=20` on the command. The Makefile default is 200 steps. A step limit controls the number of model actions. Total token spend also depends on the size of each request and response.

### Grade an existing patch

```bash
make check-part1
```

The [grader](../scripts/evaluate.py) applies `artifacts/fix.patch` in a fresh container and then adds the [public test](../tasks/chess-terminal-move/public_tests/test_patch.diff). Look for `FAIL_TO_PASS (1/1)`, `PASS_TO_PASS (9/9)` and `RESOLVED: yes`. A different patch can be selected with `PATCH=path/to/change.patch`. Pass the same override when starting chess.

The [comparison report](Coding-Agent-Comparison.md) counts the original submission as trial one and regrades it alongside two new runs. The historical patch and raw transcripts are outside Git. The [walkthrough](../notebooks/CMU_11_768_Assignment_1_Project_Walkthrough.ipynb) tests a reconstructed repair without a live model.

## Compare context settings

Use the same [Django issue](../tasks/swebench/django__django-15368/problem_statement.md) and model twice. The task uses its own published Docker image and does not require a chess patch. The second run needs separate paths for **both** the patch and trajectory. The report command expects the filenames below.

```bash
with_deepseek make run-swebench-agent INSTANCE=django__django-15368 COMPACT_THRESHOLD=6000
make check-swebench INSTANCE=django__django-15368

with_deepseek make run-swebench-agent INSTANCE=django__django-15368 COMPACT_THRESHOLD=0 \
  SWEBENCH_PATCH=artifacts/django__django-15368-baseline.patch \
  SWEBENCH_TRAJECTORY=artifacts/django__django-15368-baseline-trajectory.json
make check-swebench INSTANCE=django__django-15368 \
  SWEBENCH_PATCH=artifacts/django__django-15368-baseline.patch

make report-tokens
```

The first run summarizes older steps when the prompt reaches the threshold and enough complete steps are available. Zero disables compaction. Check both patch verdicts before comparing `artifacts/token-usage-analysis.md` with the [recorded token report](reports/token-usage-analysis.md). Include summary calls, cached input, uncached input and output when estimating costs.

## Play on the repaired app

Pass a patch that cleared both test groups. The [chess runner](../src/assignment/chess_sandbox.py) applies it to a fresh copy of the pinned app, starts a server and waits for its health check. Here is a short run with a 15-step limit.

```bash
AGENT_STRIP_REASONING=1 with_deepseek make run-chess-agent STEPS=15
```

The runner exits with a nonzero status when it reaches the step limit before the game ends. Once the agent starts, the [CLI](../src/assignment/cli.py) saves the last known board to `artifacts/game-result.json` and the conversation to `artifacts/part3-trajectory.json` even on an early stop. Check `run_stopped_early` and `game_over` before calling a game complete.

| Setting | Default | Effect |
| --- | --- | --- |
| `STEPS` | 200 | Limits model steps. Rejected calls can use a step without advancing the game. |
| `CHESS_TIMEOUT` | 7,200 seconds in Make | Limits the container lifetime. The CLI alone defaults to 1,800 seconds. |
| `CHESS_COMPACT` | 0 | Set a positive token threshold to summarize older chess turns. |
| `AGENT_STRIP_REASONING` | Off | Set to `1` to omit earlier reasoning fields from subsequent prompts. |
| `--max-unreachable-steps` | 3 | The CLI stops after this many consecutive steps without reaching the server. An illegal move can still be corrected. |

**Why the limits matter.** During the first long run the sandbox expired after 30 minutes. The model made 138 further calls to the unavailable server. That failure prompted the [stop rule](../src/assignment/agent/chess_agent.py) and [regression tests](../tests/test_chess_circuit_breaker.py). We stopped the second long run early. The [learning log](Learning-Progress.md#3-what-weve-finished) records the settings and costs.

### Score a saved game

```bash
uv run --locked python scripts/eval_chess_trajectory.py \
  artifacts/part3-trajectory.json artifacts/game-result.json \
  artifacts/part3-score.json
```

The scorer matches direct `play_move` calls to observations and counts accepted, errored and unknown outcomes. Check `final_observations` if the last move is unknown. Moves inside a Python snippet fall outside this count.

### Compare board views

Run one pair per model. Each pair changes whether the agent sees a list of legal moves. These are **four live runs**. Run the commands individually and check the output after each stop. Keep the Make target names below so [the report script](../scripts/report_observation_experiment.py) finds the expected files.

```bash
AGENT_STRIP_REASONING=1 with_deepseek make run-obs-deepseek-no-legal STEPS=15 DEEPSEEK_MODEL=deepseek-flash
AGENT_STRIP_REASONING=1 with_deepseek make run-obs-deepseek-legal STEPS=15 DEEPSEEK_MODEL=deepseek-flash
AGENT_STRIP_REASONING=1 with_openai make run-obs-gpt-oss-no-legal STEPS=15 GPT_OSS_MODEL=gpt-5-mini
AGENT_STRIP_REASONING=1 with_openai make run-obs-gpt-oss-legal STEPS=15 GPT_OSS_MODEL=gpt-5-mini
make report-obs
```

The `gpt-oss` filename identifies the original comparison slot. For these commands the model is `gpt-5-mini`. Verify all four rows are present in `artifacts/observation-experiment.md`. The script skips missing trajectories. The [recorded report](reports/observation-experiment.md) also covers per-step timing and tokens. One short run per setting gives limited evidence, especially since the agents reached different positions.

### Run the chess skill

```bash
AGENT_STRIP_REASONING=1 with_deepseek make run-python-skill-agent STEPS=6
```

Inspect `artifacts/part3-python-skill-trajectory.json` and `artifacts/part3-python-skill-result.json`. Look for `invoke_skill` loading [`select-move`](../tasks/chess-skills/select-move/SKILL.md), followed by `run_python`. The skill allows a first-move shortcut. On later moves, the snippet should use `simulate_move` to examine candidates and Black’s replies, then issue one `play_move` to update the live game. Check the actual code and resulting board against the skill instructions.

## Further experiments and troubleshooting

| Situation | What to inspect |
| --- | --- |
| The source check fails | `make verify-sources` expects a clean `chess_app/` checkout at the [task revision](../tasks/chess-terminal-move/task.json). Check `git -C chess_app status` and `git -C chess_app rev-parse HEAD`. Preserve local edits. Use `make setup` if the checkout is missing. |
| Docker works but the chess app fails | `make test-chess-docker` isolates the app build and loopback API test. Check image downloads and the first failing build layer. |
| A report cannot find its inputs | A new clone contains the [committed reports](reports/). Raw trajectories stay outside Git. Generate both Django trajectories or the four chess trajectories and results before rebuilding the corresponding report. |
| A tool reply disappears from a log | The [repair notes and two patches](../tasks/chess-trajectory-logging/experiment-records/) document the missing role field, the revised task and the regression results. |
| OpenCode is unavailable | [Check the backend](OPENCODE_BACKEND.md) with `make opencode-probe` before trying the [comparison procedure](Coding-Agent-Comparison.md#4-procedure). This contacts an external service. The free tier blocked the comparison, so there was no head-to-head result. `make compare-report` updates the tracked comparison document. |

For the reasoning behind the manual feedback loop and the decision to drop Harness², see the [engineering log](Learning-Progress.md). The separate [Codex CLI exploration](Codex-CLI-Exploration.md) was retired. Neither is required to run the agents.
