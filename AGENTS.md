# AGENTS.md — 02-ai-repository-cleanup

Repository cleanup toolkit for the `Aldo-f` GitHub organization. Bash scripts that audit, prune, and template-apply across multiple repos.

## OVERVIEW

Scripts that discover orphaned repos, apply README templates, and clean up stale branches. Drives `Aldo-f/*` organization hygiene. Uses `gh` CLI + shell sourcing.

## STRUCTURE

```
02-ai-repository-cleanup/
├── lib/                  # Sourced library (env, logging, repo_ops, discovery)
│   ├── env.sh            # Environment setup
│   ├── logging.sh        # Logging helpers
│   ├── repo_ops.sh       # Repo operations (clone, branch, tag)
│   └── discovery.sh      # Repo discovery via gh API
├── scripts/              # Executable entrypoints
├── templates/            # README templates applied across repos
├── tests/                # Test scripts
├── apply-readme-template.sh   # Apply README template to repos
├── cleanup-master.sh          # Prune stale master branches
├── cleanup-test.sh            # Test cleanup in dry-run mode
├── generate-final-template.sh # Generate final README template
└── verify-setup.sh            # Verify gh auth + tooling
```

## WHERE TO LOOK

| Task | Location |
|------|----------|
| Add repo operation | `lib/repo_ops.sh` |
| Add discovery query | `lib/discovery.sh` |
| Modify README template | `templates/` or `generate-final-template.sh` |
| Run cleanup | `scripts/cleanup-master.sh` |

## CONVENTIONS

- **Shell sourcing**: `lib/*.sh` are sourced, not executed — functions only
- **gh CLI**: all GitHub API calls go through `gh` (auth via `gh auth login`)
- **Dry-run first**: `cleanup-test.sh` tests before `cleanup-master.sh` runs
- **Idempotent**: re-running is safe; already-clean repos are skipped

## ANTI-PATTERNS

- ❌ Don't run `cleanup-master.sh` without `cleanup-test.sh` first
- ❌ Don't modify `lib/*.sh` without updating callers
- ❌ Don't commit `.env` with GitHub tokens

## COMMANDS

```bash
./verify-setup.sh              # check gh auth + tooling
./cleanup-test.sh             # dry-run cleanup
./cleanup-master.sh           # prune stale master branches
./apply-readme-template.sh    # apply README template
```

## NOTES

- `02-ai-opencode/` is empty (permissions `drwx------`) — not a code dir, skip it
- `02-ai-hermes-skills/` contains only `graphify-out/` — no source, skip it