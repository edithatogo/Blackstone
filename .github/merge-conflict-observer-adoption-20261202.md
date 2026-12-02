# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/Blackstone` on `master`, starting from commit
`5cd22c249421188317e791e5b06aa38a7bbe642e` (tree `8332feea5fc0e92f7adb28231e21ff9f9e467af0`).
This is the repositories-with-other-open-PRs rollout cohort; that retained census
classification is not a fresh assertion that every current PR is conflict-free.

This fork-specific source observer leaves the legal-language prototype, spaCy interfaces, citations, entity extraction and model assets unchanged. It does not acquire a model, process legal records or imply that an extracted label is a verified legal conclusion.

Both the reusable workflow reference and `standards_revision` select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`.
The selected `.github/workflows/reusable-merge-conflict-reconcile.yml` has Git blob
`8f05c4e0f48445c1c45da0027a9f3541a2dd49f2` and SHA-256
`6d88a693cd681cbe03b426679deb68c1b780948c87e8467931eca636a46c90a4`.

The caller grants only `contents: read` and `pull-requests: read`, with no local
checkout or steps and no inherited secrets. The shared job checks out its fixed
central source with credential persistence disabled. It may acquire bounded
public Git objects and construct at most two isolated proposals per invocation;
its actual job timeout is 12 minutes. Repository/PR writes, merges, model
execution and automatic acceptance are not authorized.

PR events, pushes to the actual default branch, eligible workflow wake-ups,
daily checks and manual invocation request reconciliation. The self-loop guard
excludes the three central reconciliation workflow names. Serial GitHub
concurrency may coalesce pending events; it does not guarantee an independent
run for every event.

## Ownership and qualification

The complete current open-PR file lists were checked: #5 (`0cdfed35ab9b`), #2 (`2c279bee2b41`).
Neither new path overlaps those PRs. No existing workflow, native source,
shared governance file, setting or test gate is changed.

The proposed caller passed actionlint 1.7.12 and Zizmor 1.31.1 with
`--offline --persona pedantic`. Exact canonical source/caller checks and 16
negative controls rejected altered source refs/inputs, write permissions,
inherited secrets, caller execution, unbounded timeouts, weakened serialization
or event guards, wrong branches, duplicate YAML keys and unsafe shared checkout
settings. The actual shared source bytes and 12-minute bound were verified.
The exact two-file additive diff and whitespace are checked before handoff.

The existing native workflow uses Python 3.7 and a remote en_blackstone_proto 0.0.1 model before flake8 blackstone and pytest tests/. That historical model-dependent suite was not run in this source-only preparation. Its checks and the privacy workflow remain unchanged and final proposed-head requirements must pass before integration. No modern Python or legal extraction qualification is claimed.

## Integration

- [x] Prepare the reviewable caller and source qualification evidence.
- [ ] Recheck the current base, path ownership and applicable checks on the published PR.
- [ ] Integrate through the normal repository process after required checks pass.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this new caller. No installation on a user computer or upstream
fork is implied. Existing application, data, release and security owners retain
their authority.

## Applicable source context

[README.md](https://github.com/edithatogo/Blackstone/blob/5cd22c249421188317e791e5b06aa38a7bbe642e/README.md)

[CONTRIBUTING.md](https://github.com/edithatogo/Blackstone/blob/5cd22c249421188317e791e5b06aa38a7bbe642e/CONTRIBUTING.md)

[.github/workflows/main.yml](https://github.com/edithatogo/Blackstone/blob/5cd22c249421188317e791e5b06aa38a7bbe642e/.github/workflows/main.yml)

[.github/pull_request_template.md](https://github.com/edithatogo/Blackstone/blob/5cd22c249421188317e791e5b06aa38a7bbe642e/.github/pull_request_template.md)
