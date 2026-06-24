# Issue Tracker Configuration

## Location

- **Tracker**: Local markdown (`.scratch/` directory)
- **Issue format**: Markdown files in `.scratch/<feature-name>/` folders
- **No external PRs**: Not applicable (local-only tracker)

Issues live as markdown files under `.scratch/` in this repository. Each feature or issue gets its own folder with a markdown file inside.

## Directory structure

```
.scratch/
├── feature-bidhub-mvp/
│   └── README.md (issue details)
├── ux-improvement/
│   └── README.md
└── bug-ppt-generation/
    └── README.md
```

## How skills use this

- `to-issues`: Creates new `.scratch/<feature>/README.md` files via markdown
- `triage`: Updates triage labels in frontmatter (YAML)
- `to-prd`: Publishes PRD as `.scratch/prd-<name>/README.md`
- `qa`: Reads issues from `.scratch/` to understand features

## Issue format

Each `.scratch/<feature>/README.md` file includes YAML frontmatter with metadata:

```markdown
---
title: Feature title
status: needs-triage
labels: [needs-triage]
created_at: 2026-06-24
updated_at: 2026-06-24
---

## Description
Issue details here...

## Acceptance Criteria
- Criterion 1
- Criterion 2

## Implementation Notes
Any relevant technical notes...
```

## Labels in local markdown

Labels are stored in YAML frontmatter:
- `needs-triage` — maintainer needs to evaluate
- `needs-info` — waiting on reporter
- `ready-for-agent` — fully specified, agent-ready
- `ready-for-human` — needs human implementation
- `wontfix` — will not be actioned

## Workflow

**Creating an issue**:
```bash
mkdir -p .scratch/my-feature
cat > .scratch/my-feature/README.md << 'EOF'
---
title: My Feature
status: needs-triage
labels: [needs-triage]
created_at: 2026-06-24
---

## Description
Feature description here...

## Acceptance Criteria
- Criterion 1
EOF
```

**Updating labels**:
Edit the YAML frontmatter in the `.scratch/<feature>/README.md` file directly:
```yaml
labels: [ready-for-agent]
status: ready-for-agent
```

**Converting to ready-for-agent**:
```bash
# Update status in .scratch/feature/README.md
status: ready-for-agent
labels: [ready-for-agent]
```

## Benefits of local markdown

- ✅ Version controlled in git (full history)
- ✅ Human-readable (no special tools needed)
- ✅ No external dependency (no GitHub account needed)
- ✅ Good for solo projects or internal teams
- ✅ Easy to track changes in pull requests
- ✅ Lightweight and portable

## Integration with git

All `.scratch/` files are committed to git:
```bash
git add .scratch/
git commit -m "Add feature request: my-feature"
```

This creates a full audit trail of all issues and changes.
