# Contributing to groovebook

## The easiest way: use groove

If you have groove installed, run `/groove-groovebook-publish` after a compound session. groove will:
1. Prompt you to describe the learning
2. Help you redact repo-specific context
3. Suggest a topic and slug
4. Fork this repo, create a branch, write the file, and open a PR

## Manual contribution

1. **Fork** this repo
2. **Create a branch**: `learning/<YYYY-MM-DD>-<slug>` (e.g. `learning/2026-03-07-plan-before-exec`)
3. **Write your learning** at `learned/<topic>/<YYYY-MM-DD>-<slug>.md`
4. **Open a PR** using the PR template

## File format

```markdown
# <One-sentence title>

**Date**: YYYY-MM-DD
**Groove skill area**: compound | plan | review | daily | tasks | memory
**Context**: What triggered this learning (brief, no repo-specific details)

## Learning

<The insight — concise, portable, applicable to other projects>

## Why it matters

<Optional: what goes wrong without this>
```

## What makes a good learning

- Portable — applies to other projects and teams, not just yours
- Concrete — describes a specific pattern or behaviour, not vague advice
- Brief — one insight per file; split if it's two separate things
- Redacted — no internal codenames, client names, or private URLs

## Review process

PRs are reviewed by the community. Approval = the learning is considered portable and well-expressed. Merge does not imply endorsement — the corpus is descriptive, not prescriptive.

If a learning warrants a change to groove's skills themselves, open a companion PR at [andreadellacorte/groove](https://github.com/andreadellacorte/groove) and link both PRs.
