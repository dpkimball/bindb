# Pull Request Checklist

**For AI assistants and humans:** complete this **before** `gh pr create` (or before
asking for review on an already-open PR). Paste a checked copy into
`docs/issues/<N>/validation.md` when using the Delivery Agent.

Do not skip local lint/test/build. CI is confirmation, not the first gate.

## Pre-PR requirements

### Git workflow
- [ ] On a feature branch (never `master`)
- [ ] Fetched latest `origin/master`; branch is rebased or mergeable
- [ ] No parallel feature branch for the same issue / overlapping paths
- [ ] Issue exists; PR body will include `Implements #N` (or `Closes #N` only when AC is fully met on merge)
- [ ] Do **not** merge unless the human explicitly asks in the same message

### Code quality
- [ ] `cargo fmt -- --check` passes (`make lint`)
- [ ] `cargo clippy --all-targets -- -D warnings` passes (`make lint`)
- [ ] No secrets, API keys, or credentials in the diff

### Testing
- [ ] `cargo test --locked --all` passes (`make test`)
- [ ] New behavior has regression coverage (unit and/or integration under `tests/`)
- [ ] Record exact command + exit code in the PR Test plan

### Post-PR
- [ ] CI green (or failures explained with next action)
- [ ] PR Test plan checks off what was actually run — not aspirational boxes
