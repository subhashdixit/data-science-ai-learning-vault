# Software Engineering

*Last updated: 27 November 2026 · Simple explanations, editable processes and detailed topic notes.*

**Contents**

- [01 · Start here](#se-start)
- [02 · Follow one complete process](#se-worked-process)
- [03 · Software Engineering for Data and AI](#se-software-engineering-for-data-and-ai)
- [04 · Turn an experiment into dependable code](#practice-turn-an-experiment-into-dependable-code)
- [05 · Linux Shell and CLI](#linux-shell-and-cli)
    - [5.1 · Files Processes Permissions and Pipes](#files-processes-permissions-and-pipes)
- [06 · Python Engineering](#python-engineering)
    - [6.1 · Modules Package Layouts and Dependency Locking](#modules-package-layouts-and-dependency-locking)
    - [6.2 · Type Hints and Data Contracts](#type-hints-and-data-contracts)
    - [6.3 · Unit Integration and Regression Tests](#unit-integration-and-regression-tests)
    - [6.4 · Debugging Profiling and Structured Logging](#debugging-profiling-and-structured-logging)
- [07 · HTTP APIs JSON and Authentication Basics](#http-apis-json-and-authentication-basics)
- [08 · Reproducible Environments and Random Seeds](#reproducible-environments-and-random-seeds)
- [09 · Concurrency Parallelism and Memory](#concurrency-parallelism-and-memory)
- [10 · Turn a one-off batch into a supportable job](#practical-case)
- [11 · Development Tools](#se-development-tools)
- [12 · Make an analysis repeatable](#practice-make-an-analysis-repeatable)
- [13 · Git and GitHub](#git-and-github)
- [14 · Jupyter Notebooks](#jupyter-notebooks)
- [15 · VS Code](#vs-code)
- [16 · Virtual Environments](#virtual-environments)
- [17 · Package Management](#package-management)
- [18 · Investigate a model that only runs on one laptop](#se-investigate-a-model-that-only-runs-on-one-laptop)

<a id="se-start"></a>
## 01 · Start here

**Software engineering makes useful code understandable, testable and safe to change.** For data work, separate the calculation from files, databases, network calls and presentation.

![Input adapters validate data before pure domain logic and output adapters](../../images/curriculum/01-Foundations/07-Software-Engineering/001-se-boundaries.png)

| Part | Responsibility | Useful check |
|---|---|---|
| CLI/API | Receive a request | Types, units and allowed operations |
| Domain function | Calculate the result | Same inputs give the intended result without hidden I/O |
| Adapter | Read/write a file, database or service | Timeouts, retries, errors and idempotency |
| Configuration | Environment-specific settings | No hardcoded secrets |
| Tests/logging | Detect failure and explain execution | Reproducible inputs and useful identifiers |

A module groups code; a package groups modules. Pin/lock dependencies for reproducible environments and record the interpreter version. A virtual environment separates dependencies; it is not a complete security boundary.


<a id="se-worked-process"></a>
## 02 · Follow one complete process

A shipping quote takes an amount in integer minor units and an express flag. Keep this business rule independent from an API or CSV reader.

```python
def shipping_quote(amount_minor: int, *, express: bool = False) -> int:
    if isinstance(amount_minor, bool) or not isinstance(amount_minor, int):
        raise TypeError("amount must be an integer")
    if amount_minor < 0:
        raise ValueError("amount must be nonnegative")
    return amount_minor + (200 if express else 100)

assert shipping_quote(1000) == 1100
assert shipping_quote(1000, express=True) == 1200
```

| Boundary | Test |
|---|---|
| Pure rule | Normal, zero, invalid type and negative amount |
| Input adapter | Correct schema, missing fields and invalid units |
| Integration | A real temporary file/database or controlled test service |
| Regression | Previously fixed failures remain fixed |
| Contract | Producer/consumer agree on names, types and error formats |

![Unit, integration and regression evidence precede a reproducible release](../../images/curriculum/01-Foundations/07-Software-Engineering/002-se-release-tests.png)

Type hints describe an interface; they do not automatically validate runtime data. Tests should check behavior, not repeat implementation lines. Mock an external boundary when useful, but retain integration evidence that the real boundary works.

For a batch job: version input → validate → calculate → write to a temporary/staged destination → commit atomically where supported → record status. A retry must not duplicate an already completed operation.

Use Git commits for reviewable changes. Branch, inspect the diff, run relevant checks, then merge under the project’s policy. Notebooks are useful for exploration; restart and run top-to-bottom before calling an analysis reproducible. Move reusable logic into tested modules.

Logs should identify a run/record and the failed stage without exposing credentials or private payloads. Debug correctness before profiling speed. An HTTP timeout is an unknown outcome, not proof that the server did nothing; retry according to the operation’s idempotency contract.


<a id="se-software-engineering-for-data-and-ai"></a>
## 03 · Software Engineering for Data and AI




<a id="practice-turn-an-experiment-into-dependable-code"></a>
## 04 · Turn an experiment into dependable code

A data contract works like a plug shape. If the connector changes, fail clearly before sending power to the wrong pins.


**Define a contract** → **Separate concerns** → **Verify in a clean run**

If area arrives as a string in square feet after the service expects numeric m², validate schema and units, add a known-input regression test, then rerun training or serving with the same conversion.


| Situation | What to try |
| --- | --- |
| One pure transformation | Unit test edge cases and invariants. |
| Several services must agree | Use an integration or contract test. |
| Performance is poor | Profile first and fix the measured bottleneck. |


<a id="linux-shell-and-cli"></a>
## 05 · Linux Shell and CLI

![Use the shell to navigate, run repeatable transformations, and inspect commands before automating them. Print a small input sample and verify the working directory. A script should use explicit inputs and return a nonzero status on failure.](../../images/curriculum/01-Foundations/02-Software-Engineering-for-Data-and-AI/003-linux-shell-and-cli.png)

Use the shell to navigate, run repeatable transformations, and inspect commands before automating them. Print a small input sample and verify the working directory. A script should use explicit inputs and return a nonzero status on failure.


<a id="files-processes-permissions-and-pipes"></a>
### 5.1 · Files Processes Permissions and Pipes

![A process runs with an environment and can read standard input and write standard output and standard error. Pipes feed one command's output to another. Use restrictive permissions for sensitive files and check exit codes. A pipeline can appear successful if the final command exits cleanly after an earlier failure.](../../images/curriculum/01-Foundations/02-Software-Engineering-for-Data-and-AI/004-files-processes-permissions-and-pipes.png)

A process runs with an environment and can read standard input and write standard output and standard error. Pipes feed one command's output to another. Use restrictive permissions for sensitive files and check exit codes. A pipeline can appear successful if the final command exits cleanly after an earlier failure.


<a id="python-engineering"></a>
## 06 · Python Engineering

Keep domain calculations importable and let entry points handle configuration and I/O. A notebook can call the same transformation that a batch process runs. This reduces duplicated logic and makes the calculation testable on small fixtures.


<a id="modules-package-layouts-and-dependency-locking"></a>
### 6.1 · Modules Package Layouts and Dependency Locking

![Group modules by responsibilities and expose a stable API for callers. A lockfile records exact resolved dependencies for repeatable installation. When upgrading dependencies, rebuild from scratch and run tests rather than relying on an existing environment's unstated packages.](../../images/curriculum/01-Foundations/02-Software-Engineering-for-Data-and-AI/006-modules-package-layouts-and-dependency-locking.png)

Group modules by responsibilities and expose a stable API for callers. A lockfile records exact resolved dependencies for repeatable installation. When upgrading dependencies, rebuild from scratch and run tests rather than relying on an existing environment's unstated packages.


<a id="type-hints-and-data-contracts"></a>
### 6.2 · Type Hints and Data Contracts

![Use type hints for static checks and clear signatures. Validate external data at runtime because type hints alone do not reject a broken payload. A useful record contract includes types, units, nullable fields, key uniqueness, and any ordering assumptions.](../../images/curriculum/01-Foundations/02-Software-Engineering-for-Data-and-AI/007-type-hints-and-data-contracts.png)

Use type hints for static checks and clear signatures. Validate external data at runtime because type hints alone do not reject a broken payload. A useful record contract includes types, units, nullable fields, key uniqueness, and any ordering assumptions.


<a id="unit-integration-and-regression-tests"></a>
### 6.3 · Unit Integration and Regression Tests

![Unit tests check a calculation in isolation, integration tests check boundaries such as a real database adapter, and regression tests capture a specific old failure. For a price aggregator, test an empty input, duplicate IDs, and a known reconciliation total.](../../images/curriculum/01-Foundations/02-Software-Engineering-for-Data-and-AI/008-unit-integration-and-regression-tests.png)

Unit tests check a calculation in isolation, integration tests check boundaries such as a real database adapter, and regression tests capture a specific old failure. For a price aggregator, test an empty input, duplicate IDs, and a known reconciliation total.

**Worked process — A test fixture checks the transformation contract at the actual boundary**

![A test fixture checks the transformation contract at the actual boundary. Input has 3 order IDs; one event is delivered twice. Raw deliveries=4; unique event IDs=3. If amounts are (10,20,30) and the 20 event repeats, raw sum=80 while the deduplicated sum=60. Assert 3 published records totaling 60 after both the initial run and its retry.](../../images/curriculum/01-Foundations/02-Software-Engineering-for-Data-and-AI/014-unit-integration-and-regression-tests-worked-calculation.png)

Input has 3 order IDs; one event is delivered twice.

Build a fixture that enters through the normal ingestion function, exercises deduplication, and checks the published grain and sum. Retry the same run key.

Raw deliveries=4; unique event IDs=3. If amounts are [10,20,30] and the 20 event repeats, raw sum=80 while the deduplicated sum=60.

Assert 3 published records totaling 60 after both the initial run and its retry.

**When this helps.** Use a regression fixture that would fail for the duplicate-delivery bug and an integration check for the storage contract.

**Check before applying.** A unit test of a helper alone can miss a caller that bypasses it. Check partial failures and retries through the actual public entry point.


<a id="debugging-profiling-and-structured-logging"></a>
### 6.4 · Debugging Profiling and Structured Logging

![Reproduce the smallest failing input, inspect intermediate state, and write down the discovered invariant. Profile before optimizing. Use structured log fields such as run ID, partition, and records processed so logs can be filtered. Omit secrets and personal records.](../../images/curriculum/01-Foundations/02-Software-Engineering-for-Data-and-AI/009-debugging-profiling-and-structured-logging.png)

Reproduce the smallest failing input, inspect intermediate state, and write down the discovered invariant. Profile before optimizing. Use structured log fields such as run ID, partition, and records processed so logs can be filtered. Omit secrets and personal records.


<a id="http-apis-json-and-authentication-basics"></a>
## 07 · HTTP APIs JSON and Authentication Basics

![An HTTP client sends a method, URL, headers, and often a JSON body. Handle status classes, timeouts, and malformed responses explicitly. Authentication proves identity and authorization limits permitted actions. Store credentials outside code and retry only when the operation can be retried safely.](../../images/curriculum/01-Foundations/02-Software-Engineering-for-Data-and-AI/010-http-apis-json-and-authentication-basics.png)

An HTTP client sends a method, URL, headers, and often a JSON body. Handle status classes, timeouts, and malformed responses explicitly. Authentication proves identity and authorization limits permitted actions. Store credentials outside code and retry only when the operation can be retried safely.


<a id="reproducible-environments-and-random-seeds"></a>
## 08 · Reproducible Environments and Random Seeds

![Record the input snapshot, dependencies, configuration, split, seeds, and environment. Some parallel hardware operations can still be nondeterministic. Decide which outputs must match exactly and which can be compared within a numerical tolerance.](../../images/curriculum/01-Foundations/02-Software-Engineering-for-Data-and-AI/011-reproducible-environments-and-random-seeds.png)

Record the input snapshot, dependencies, configuration, split, seeds, and environment. Some parallel hardware operations can still be nondeterministic. Decide which outputs must match exactly and which can be compared within a numerical tolerance.


<a id="concurrency-parallelism-and-memory"></a>
## 09 · Concurrency Parallelism and Memory

![Concurrency overlaps work such as waiting on network requests. Parallelism executes operations simultaneously and can speed independent CPU work, but copying data into workers can dominate memory and time. Bound the number of in-flight tasks and profile throughput before increasing workers.](../../images/curriculum/01-Foundations/02-Software-Engineering-for-Data-and-AI/012-concurrency-parallelism-and-memory.png)

Concurrency overlaps work such as waiting on network requests. Parallelism executes operations simultaneously and can speed independent CPU work, but copying data into workers can dominate memory and time. Bound the number of in-flight tasks and profile throughput before increasing workers.


<a id="practical-case"></a>
## 10 · Turn a one-off batch into a supportable job

![Situation. A daily scoring job receives 50,000 rows and may restart halfway. Generate outputs under a run ID tied to input snapshot and model version, then publish only once validation passes. Consumers should never read a partially written output. Reason through it. Unit-test input validation, integration-test the job with a small snapshot, and assert output grain, schema, and value ranges. Make a repeat run with the same key return the same published records. Verify. Monitor freshness and count as well as uptime. An HTTP-successful job that published zero rows still failed the business contract. Include the owner, input manifest, and previous known-good partition in the incident alert.](../../images/curriculum/01-Foundations/02-Software-Engineering-for-Data-and-AI/013-practical-case.png)

A daily scoring job receives 50,000 rows and may restart halfway. Generate outputs under a run ID tied to input snapshot and model version, then publish only once validation passes. Consumers should never read a partially written output.

Unit-test input validation, integration-test the job with a small snapshot, and assert output grain, schema, and value ranges. Make a repeat run with the same key return the same published records.

Monitor freshness and count as well as uptime. An HTTP-successful job that published zero rows still failed the business contract. Include the owner, input manifest, and previous known-good partition in the incident alert.


<a id="se-development-tools"></a>
## 11 · Development Tools




<a id="practice-make-an-analysis-repeatable"></a>
## 12 · Make an analysis repeatable

A notebook is a workbench. Git records the plans, and an environment records which tools were on the bench.


**Isolate** → **Record** → **Verify**

A plot works after you run cells out of order. Restart, run all, and find the missing dependency or hidden variable. Extract reusable transformations once the sequence is stable.


| Situation | What to try |
| --- | --- |
| Exploring an idea | Use a notebook and keep cell order clear. |
| Building a repeatable job | Use a script or module with tests. |
| Sharing a change | Use Git history and exclude secrets and raw data. |


<a id="git-and-github"></a>
## 13 · Git and GitHub

![Track small, explainable changes in Git. Review git diff before staging, commit related edits together, and use a remote branch and pull request for review. Data snapshots and credentials need separate storage controls. A commit records code changes but does not automatically capture pipeline inputs.](../../images/curriculum/01-Foundations/01-Programming/05-Development-Tools/003-git-and-github.png)

Track small, explainable changes in Git. Review `git diff` before staging, commit related edits together, and use a remote branch and pull request for review. Data snapshots and credentials need separate storage controls. A commit records code changes but does not automatically capture pipeline inputs.


<a id="jupyter-notebooks"></a>
## 14 · Jupyter Notebooks

![Use cells for exploration and visual feedback. Run from a fresh kernel in order before sharing so hidden variables cannot manufacture a successful result. Move repeated transformations into importable, tested functions once the logic stabilizes.](../../images/curriculum/01-Foundations/01-Programming/05-Development-Tools/004-jupyter-notebooks.png)

Use cells for exploration and visual feedback. Run from a fresh kernel in order before sharing so hidden variables cannot manufacture a successful result. Move repeated transformations into importable, tested functions once the logic stabilizes.


<a id="vs-code"></a>
## 15 · VS Code

![Configure the project interpreter and run or debug code in that same environment. A breakpoint lets you inspect an intermediate table before its next transformation. Verify the working directory when an editor run succeeds while the same command fails in the shell.](../../images/curriculum/01-Foundations/01-Programming/05-Development-Tools/005-vs-code.png)

Configure the project interpreter and run or debug code in that same environment. A breakpoint lets you inspect an intermediate table before its next transformation. Verify the working directory when an editor run succeeds while the same command fails in the shell.


<a id="virtual-environments"></a>
## 16 · Virtual Environments

![Isolate project dependencies with python -m venv .venv, then invoke the environment's Python. This prevents one project upgrade from changing another. Add the environment directory to ignore rules and commit the manifest or lockfile needed to rebuild it.](../../images/curriculum/01-Foundations/01-Programming/05-Development-Tools/006-virtual-environments.png)

Isolate project dependencies with `python -m venv .venv`, then invoke the environment's Python. This prevents one project upgrade from changing another. Add the environment directory to ignore rules and commit the manifest or lockfile needed to rebuild it.

**Worked process — Reproduce a failure by tracing the interpreter and dependency resolution**

![Reproduce a failure by tracing the interpreter and dependency resolution. Project A requires package version 1; project B requires version 2. If both commands use environment A, both import version 1. Pointing B to its own environment changes its resolved version to 2. The decisive check is the interpreter executable plus the imported module path, followed by a small entry-point smoke run.](../../images/curriculum/01-Foundations/01-Programming/05-Development-Tools/009-virtual-environments-worked-calculation.png)

Project A requires package version 1; project B requires version 2.

Create separate environments, install each project specification, and run each command through its intended interpreter. Then compare import paths and installed versions.

If both commands use environment A, both import version 1. Pointing B to its own environment changes its resolved version to 2.

The decisive check is the interpreter executable plus the imported module path, followed by a small entry-point smoke run.

**When this helps.** Use an environment specification to make dependency selection repeatable for collaborators and CI.

**Check before applying.** A notebook kernel can keep using a different interpreter from the terminal. Check both execution paths explicitly.


<a id="package-management"></a>
## 17 · Package Management

![A manifest communicates what the code needs, while a lockfile records the resolved dependency set. Use a declared Python version and reproduce the setup on a fresh environment. For installs, prefer python -m pip so the command targets the interpreter you will execute.](../../images/curriculum/01-Foundations/01-Programming/05-Development-Tools/007-package-management.png)

A manifest communicates what the code needs, while a lockfile records the resolved dependency set. Use a declared Python version and reproduce the setup on a fresh environment. For installs, prefer `python -m pip` so the command targets the interpreter you will execute.


<a id="se-investigate-a-model-that-only-runs-on-one-laptop"></a>
## 18 · Investigate a model that only runs on one laptop

![Situation. A training notebook runs locally but the CI environment fails on a NumPy import. Compare interpreter paths, Python versions, and the installed dependency tree before changing model code. Reason through it. Reproduce in a clean virtual environment using the project dependency specification. Then try a small model fit from a script outside the notebook. That reveals hidden notebook state, surprising working directories, and differences in installed packages. Verify. Commit source and environment definitions. Keep local caches and large model runs out of Git. A CI fixture should run from a fresh checkout and fail if essential generated files are silently assumed to exist.](../../images/curriculum/01-Foundations/01-Programming/05-Development-Tools/008-practical-case.png)

A training notebook runs locally but the CI environment fails on a NumPy import. Compare interpreter paths, Python versions, and the installed dependency tree before changing model code.

Reproduce in a clean virtual environment using the project dependency specification. Then try a small model fit from a script outside the notebook. That reveals hidden notebook state, surprising working directories, and differences in installed packages.

Commit source and environment definitions. Keep local caches and large model runs out of Git. A CI fixture should run from a fresh checkout and fail if essential generated files are silently assumed to exist.
