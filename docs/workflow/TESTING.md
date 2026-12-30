# Cloudflare DNS MCP: acceptance evidence

## Local verification with E.D.I.T.H.

On a Mac with E.D.I.T.H. installed, run `edith plan` from the repository root. It reads the cached default branch. Refresh `origin/main` first. A plan lists checks without running them.

Run the project checks for the affected files and record the commands, results and omissions on the pull request. If the required checks are unclear, stop before merging.

Keep all required project checks, reviews and release approvals. Missing results are a hold. Local success alone never authorizes a merge or deployment.

## Purpose

| Question | Answer |
| --- | --- |
| **Whom?** | infrastructure operator managing an explicitly selected Cloudflare zone and DNS record. |
| **What?** | tests/test_server.py covers ten registered tool schemas, missing token, delete/full-purge denial, empty-purge target and optional DNS mapper fields. |
| **Where?** | tests/test_server.py. |
| **Why it exists?** | Cloudflare DNS MCP needs this document to choose a check that proves the changed behavior without claiming broader evidence. |
| **Why this approach?** | tests/test_server.py covers ten registered tool schemas, missing token, delete/full-purge denial, empty-purge target and optional DNS mapper fields. |
| **Why it matters?** | A registration or document check cannot prove live authentication, provider state or the installed user path. |

## Required proof by behavior

tests/test_server.py covers ten registered tool schemas, missing token, delete/full-purge denial, empty-purge target and optional DNS mapper fields. It does not exercise actual create/update retry behavior, DNS propagation or zone-setting SDK compatibility. For code changes run python -m unittest discover -s tests in a verified existing environment and add targeted fake-SDK tests; live DNS mutation is a separate approved acceptance path.

## Product acceptance baseline

Expose the ten implemented tools and return structured errors for missing credentials and provider failures. Preserve record identity when updating supported fields. Require explicit targets for purges, cap URL purges to 30, and keep deletion/full-zone purge guarded. The interface does not cover Workers, Pages deployments, certificate management or all Cloudflare products.

## Evidence custody

Inspected means source/test definitions were read. Locally verified means the named executable check actually ran and its result was observed. Live verified requires the deployed, installed or user-facing path. Historical checkmarks and CI configuration are not fresh results. Use the exact candidate, environment, test input class, observed result and limitations in a receipt. Use the current task and runtime catalog to select any additional review workflow; this document does not activate a pipeline.

## Supporting sources

- [tests/test_server.py](../../tests/test_server.py)

## Document checker setup

Use Python 3.10 or newer. In a virtual environment, install the pinned dependencies with `python -m pip install -r tools/requirements-workflow.txt` before running document checkers or fixtures. CommonMark parsing distinguishes rendered links and headings from examples; CI installs the same pins.

## Continue

Return to [INDEX.md](../../INDEX.md) and finish all routes relevant to the latest task before acting. After verification, update affected owning facts, REPORT and HANDOFFS.
