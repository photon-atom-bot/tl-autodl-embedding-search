---
name: tl-autodl-embedding-search
description: Use when changing or reviewing this repository’s Transfer-Learning syntax-validation consumer, its CI/workflow wiring, or its documentation; keep verification syntax/static only.
---

# tl-autodl-embedding-search

## When to use

Use this skill for changes or review involving this repository’s validator-consumer workflow, its documentation, or how it invokes the reusable Transfer-Learning validation suite. The README identifies the consumer as calling only `tl-autodl-embedding-search`, with upstream source `Transfer-Learning/python/autodl/embedding_search.py` at commit `400dfc0533c7026a6927762a875cdf8aa2b67516`.

## Workflow

1. Read the repository README and the specific workflow file relevant to the requested change. Confirm current upstream references and trigger restrictions from those files before editing.
2. Keep changes limited to consumer configuration and documentation unless the user explicitly asks for a broader task. Do not infer undocumented validator APIs or implementation behavior.
3. For syntax-only validation, use static/syntax checks only. The README documents `python -m py_compile` as checking syntax/bytecode; it does not import the file, execute a function, or establish behavior. Do not describe this as a runtime or hardware test.
4. Respect workflow gating: the README says the caller is limited to `workflow_dispatch` pending publication of `.github/workflows/transfer-learning-validation-suite.yml`. It also says `@main` is provisional and should be pinned to the immutable suite commit SHA before the first dispatch. Verify these conditions from current repository state before changing or dispatching anything; do not broaden triggers or dispatch unless requested.
5. Report the files and checks actually inspected or changed, the exact static evidence obtained, and remaining limitations. Distinguish documented behavior from assumptions, and state when runtime behavior was not tested.

## Boundaries and safe verification

- Do not claim that syntax/bytecode compilation validates execution, correctness, model behavior, or hardware compatibility.
- Do not run benchmark or performance workloads, or other potentially expensive or hardware-affecting workloads, unless explicitly asked.
- Do not invent APIs, test coverage, workflow availability, or results. If the suite, source, or required immutable reference is unavailable, report that limitation rather than substituting an unverified check.
- Keep edits and verification proportional to the requested consumer-side task; do not perform an unrelated implementation audit.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
