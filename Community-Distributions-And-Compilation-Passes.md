# Community Distributions and Compilation Passes

This page lists distributions and compilation passes built by the community,
outside the `rticx-rs` organization.

Everything here is **community-maintained and not tested by the RTICX core
team**. Use at your own risk, and evaluate each project before depending on it.

If you built something, open a pull request against the
[wiki repository](https://github.com/rticx-rs/rtic-mc-experiments/wiki) and add
an entry below using the template. See the
[Distributor Guide](Distributor-Guide) for how to get started.

## Community Distributions

_Template — copy, fill in, and delete the fields that do not apply:_

```markdown
### <distribution name>

| Field      | Value |
|------------|-------|
| Repository | https://github.com/<owner>/<repo> |
| Target     | <architecture / chip, e.g. single-core Xtensa LX7> |
| Features   | <e.g. `swtasks`, `async`, or "none"> |
| Maintainer | @<github handle> |
| Status     | <experimental / active / unmaintained> |
| RTICX      | <core version or commit this was built against> |

<One or two sentences: what hardware it targets and what is special about it.>

```

## Community Compilation Passes

_Template — copy, fill in, and delete the fields that do not apply:_

```markdown
### <pass name>

| Field          | Value |
|----------------|-------|
| Repository     | https://github.com/<owner>/<repo> |
| Crate          | `<crate name>` |
| What it does   | <one sentence summarizing the transform> |
| Registered as  | <pre-core pass / ...> |
| Compatible     | <distributions and versions it was tested with> |
| Maintainer     | @<github handle> |
| Status         | <experimental / active / unmaintained> |

<A short paragraph: what syntax it consumes, what it expands to, and any
`#[app(...)]` or task-level arguments it introduces.>

```
