# Run the prepared Windows JobBench pilot

This pilot compares two technical-writing agents on JobBench's
`technical_writers/task1`: turn DataSync API data, developer notes and support
tickets into a migration guide, API reference, troubleshooting guide and release
notes. It uses the same managed instructions and documentation skill for both
models, with separate stamps and fresh run directories.

The deployment uses Harness²'s public `CodexSubstrate` and Agent Profiles'
`seeded_adapter`, with a Windows launcher running **Codex 0.163.0**. This is not
the stock Linux JobBench runner, whose Harness² release pins Codex 0.144.6.
The external Markdown styling reference is pre-provisioned for both models, so
web-search ability is not measured. Do not report this as an unmodified official
JobBench run. It is a baseline feasibility pilot, not skill tuning or proof that
a candidate improves unseen tasks.

## Before running

Your coordinating assistant prepares a durable pilot directory outside the
project, keeping secrets out of its records. It contains:

| Item | Purpose |
| --- | --- |
| `settings.json` | Installed Node/Codex and source paths, model IDs, provider selection and skill source; no tokens |
| `source/task_folder/` | The five original task input files |
| `source/references/` | The downloaded external style example |
| `dataset.json`, `reference.json` | Immutable source revisions/URLs and file SHA-256 values |
| `grader/RUBRICS.json` | Original grading criteria, excluded from solver workspaces |
| `prepared.json`, `captures/`, `store/` | Verified baseline captures, exported harnesses and retained package backing |

The current selected dataset revision is
`d43a66575635da0d3f6cb9a20976dc1a60f3ffc9`. Preparation downloads only the selected
task and style reference, not the full dataset. Use Node 24, Python 3.12+, the
pinned Harness² source checkout, and the prepared source checkout of Agent
Profiles. No Linux runtime installation is needed for this Windows deployment.

For Luna, use your existing ChatGPT/Codex login. For Strata, the prepared local
provider uses `http://127.0.0.1:8080/v1`, advertises
`qwen3.8-flash-next-iq2_xs`, and must support Responses streaming and tool calls.
The local provider explicitly disables OpenAI authentication. Its settings apply
only to the invoked process; no credential copying or persistent provider edits
are performed. Requests using the ChatGPT login consume subscription allowance;
this pilot does not configure a separately billed OpenAI API key.

## Check preparation without model calls

From the Agent Profiles checkout in PowerShell, replace the pilot path:

```powershell
py -3 -B integrations/harness2/jobbench_pilot.py --self-check
py -3 -B integrations/harness2/jobbench_pilot.py --root 'C:\path\to\prepared-pilot'
```

Expected output includes `Prepared and verified both baseline stamps. No model
calls.` Preparation refuses changed task/reference manifests, invalid backing,
unexpected versions or different managed baseline bytes between the models.

## Run from your own PowerShell session

The initial nested Codex probes in the coding-agent environment could contact
both models, but the executor refused even a file-read shell command under its
policy. A plain `READY` response is not sufficient evidence that a task can run.
Use your ordinary terminal so the execution follows your normal Codex policy;
do not add approval-bypass flags or disable rules to make the probe pass.

```powershell
py -3 -B integrations/harness2/jobbench_pilot.py --root 'C:\path\to\prepared-pilot' --run
```

The launcher first gives each model a harmless file-read probe. Both must return
`READY` **and** produce a successful shell-read event with that file's contents.
If either fails, the launcher records `preflight-blocked` and starts no task
rollouts. Follow any normal approval flow your executor supports; if a policy
refuses the action, report that result rather than weakening it.

If both pass, it runs the original task once per model, sequentially. Each probe
has a three-minute timeout and each task rollout a ten-minute timeout. A timeout
stops only that launcher's owned process tree. The launcher uses
`workspace-write`, disables hosted web search, and does not use unrestricted
sandbox or hook-trust flags. Checkpoints and sandbox/tool controls remain host
behavior; the launcher does not certify complete runtime isolation.

## Inspect the result

### Recorded pilot status

The owner-terminal attempt `20261023T181113Z-640e19` on October 23, 2026 ended
with `preflight-blocked`. Both models contacted their providers, but Codex
rejected `Get-Content readiness.txt` with `blocked by policy`. Neither task
rollout started and no grading occurred. Running outside the coordinating
agent did not resolve the refusal.

The saved user rules had no matching rule for the rejected command. The launcher
uses `--ignore-user-config`; the normal user configuration selects a Windows
sandbox implementation. An omitted sandbox setting is a hypothesis, not a
confirmed cause. Compare a normal interactive Codex session's harmless file-read
result and approval behavior before changing the launcher. Preserve the failed
run, and do not disable sandboxing or add blanket allow rules.

The final line prints a new `runs/<timestamp-and-suffix>/summary.json` path.
Each model has separate events, stderr, last-message output, command metadata and
workspace artifacts. Successful task runs also have four Markdown deliverables,
output hashes, a Harness² completion marker and an Agent Profiles pre-execution
rollout sidecar bound to the baseline stamp. Source and managed harness bytes are
checked again before completion is recorded. Failed or interrupted runs are not
given successful completion attribution.

`completed-ungraded` means both runs produced the four ordinary, nonempty output
files with unchanged inputs. It does **not** establish factual correctness or a
winner. Return the printed summary path to the coordinating assistant for review
and a separately recorded, common grading procedure. The stock Linux judge has
not run, no candidate is published, and promotion is not authorized by this pilot.

If a model/server/executor changes, retain the old evidence and prepare a fresh
pilot directory with the new exact identities. No configuration schema migration
is introduced by this launcher.

Continue with the [guided evaluation workflow](https://github.com/guisam/Agent-Profiles/wiki/Guided-skill-evaluation) when ready
to split tuning and held-out tasks and compare each model's baseline/candidate.
