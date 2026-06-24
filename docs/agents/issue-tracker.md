# Issue Tracker Configuration

## Location

- **Tracker**: GitHub Issues
- **Repository**: https://github.com/july5087/spec-example
- **External PRs as requests**: Yes

Issues live in GitHub Issues for this repository. The `/triage` skill will process both GitHub Issues and external PRs as request surfaces, running them through the same label states.

## How skills use this

- `to-issues`: Creates issues in GitHub Issues via `gh issue create`
- `to-prd`: Publishes PRDs as GitHub Issues with `ready-for-agent` label
- `triage`: Labels and processes incoming issues and external PRs
- `qa`: Reads issues to understand feature context and test requirements

## Workflow

**Creating an issue**:
```bash
gh issue create --title "Issue title" --body "Issue description"
```

**Adding labels**:
```bash
gh issue edit <issue-number> --add-label "ready-for-agent"
```

**Viewing issues**:
```bash
gh issue list --label ready-for-agent
```

## Issue lifecycle

1. **New issue** → `needs-triage` label (default)
2. **Under evaluation** → `needs-info` if more details needed, or keep `needs-triage`
3. **Ready** → `ready-for-agent` (fully specified, agent-ready) or `ready-for-human` (requires human implementation)
4. **Complete** → label removed or archived
5. **Rejected** → `wontfix` label

## External PRs

When enabled, `/triage` will:
- Pull external PRs into the issue queue
- Apply triage labels to PRs like issues
- Ignore PRs from collaborators (team members' in-flight PRs)
- Distinguish request PRs from collaborative work PRs
