# Tweaklet: repo-scoped

## Intent

Add repo scoping to Cicadas so initiatives and branches can specify which repository they belong to. This enables multi-repo coordination when Cicadas state is stored as a submodule and agents work in parallel via worktrees.

**Key behaviors:**
- Registry entries (initiatives, branches) gain an optional `repo` field
- `CICADAS_DEFAULT_ORG` environment variable provides fork-friendly short name resolution
- Short repo names (e.g., `cicadas`) resolve to `{CICADAS_DEFAULT_ORG}/{repo}`
- Full `org/repo` paths are used as-is

## Proposed Change

### 1. Environment Variable

`CICADAS_DEFAULT_ORG` — optional, set per-user or per-shell:

```bash
export CICADAS_DEFAULT_ORG="JacobSampson"
```

When set, short repo names like `cicadas` resolve to `JacobSampson/cicadas`.

### 2. Registry Schema (`registry.json`)

Add optional `repo` field to initiatives and branches:

```json
{
  "initiatives": {
    "my-feature": {
      "intent": "...",
      "repo": "cicadas",
      ...
    }
  },
  "branches": {
    "feat/partition-1": {
      "intent": "...",
      "repo": "OtherOrg/other-repo",
      ...
    }
  }
}
```

### 3. Script Changes

**`utils.py`** — Add repo resolution helper:
```python
def resolve_repo(repo: str | None) -> str | None:
    """Resolve short repo name to full org/repo path using CICADAS_DEFAULT_ORG."""
    if not repo:
        return None
    if "/" in repo:
        return repo  # Already full path
    default_org = os.environ.get("CICADAS_DEFAULT_ORG")
    if default_org:
        return f"{default_org}/{repo}"
    return repo  # No default_org, return as-is
```

**`kickoff.py`** — Add `--repo` argument:
- Store `repo` in initiative registry entry
- Display resolved repo in output

**`branch.py`** — Add `--repo` argument:
- Inherit from initiative if not specified
- Store `repo` in branch registry entry

**`status.py`** — Display repo info:
- Show repo (resolved) next to initiatives and branches

## Tasks

- [ ] Add `resolve_repo()` helper to `utils.py` <!-- id: 10 -->
- [ ] Update `kickoff.py` to accept `--repo` and store in registry <!-- id: 11 -->
- [ ] Update `branch.py` to accept `--repo`, inherit from initiative, store in registry <!-- id: 12 -->
- [ ] Update `status.py` to display repo information <!-- id: 13 -->
- [ ] Add unit tests for repo resolution (with/without env var) and CLI args <!-- id: 14 -->
- [ ] Verify functionality end-to-end <!-- id: 15 -->
- [ ] Significance Check: Does this warrant a Canon update? <!-- id: 16 -->
