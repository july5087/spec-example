# Triage Label Vocabulary

BidHub uses five canonical triage labels to manage the issue lifecycle and routing.

## Label definitions

| Label | 한글 | Meaning | When to use |
|-------|------|---------|-------------|
| `needs-triage` | 평가 필요 | Maintainer needs to evaluate | New issues, unclear requirements |
| `needs-info` | 정보 대기 | Waiting on reporter for clarification | Missing details, ambiguous scope |
| `ready-for-agent` | 에이전트 준비 완료 | Fully specified, agent can pick up with no context | PRD complete, requirements clear, no blocker |
| `ready-for-human` | 인간 구현 필요 | Requires human implementation | Needs manual work, can't be automated |
| `wontfix` | 처리 안 함 | Will not be actioned | Out of scope, rejected, duplicate |

## Default mapping

All labels use their default names. No customization needed for BidHub.

```
needs-triage → needs-triage
needs-info → needs-info
ready-for-agent → ready-for-agent
ready-for-human → ready-for-human
wontfix → wontfix
```

## Label transitions

**Happy path** (Issue → Implementation):
```
new issue
  ↓
needs-triage (default)
  ↓ (after evaluation)
ready-for-agent
  ↓ (agent picks up)
[implementation]
  ↓ (done)
[label removed]
```

**Clarification needed**:
```
new issue
  ↓
needs-triage
  ↓ (unclear)
needs-info
  ↓ (reporter responds)
ready-for-agent (or needs-triage again)
```

**Rejected**:
```
new issue
  ↓
needs-triage
  ↓ (evaluation)
wontfix
  ↓ (archived)
```

## Usage in BidHub

- **PRD issues** (from `/to-prd`): Automatically labeled `ready-for-agent`
- **Feature requests**: Initially `needs-triage`, then routed to `ready-for-agent` or `ready-for-human`
- **Bug reports**: Initially `needs-triage`, may need `needs-info` for reproduction steps
- **Out of scope**: Marked `wontfix` immediately

## How to apply labels

Via `gh` CLI:
```bash
# Add label
gh issue edit <number> --add-label "ready-for-agent"

# Remove label
gh issue edit <number> --remove-label "needs-triage"

# Set multiple labels
gh issue edit <number> --add-label "ready-for-agent" --remove-label "needs-triage"
```

Via GitHub web UI:
- Click "Labels" on the issue
- Select or deselect labels as needed
