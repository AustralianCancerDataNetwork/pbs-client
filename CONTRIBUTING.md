# Contributing

## Development setup

```bash
uv sync --all-extras --dev
uv run pytest -q
uv run ruff check .
```

Set `PBS_TEST_POSTGRES_URL` to a test PostgreSQL database URL when running
`pytest` to include the refresh tests. Use a role that can set
`session_replication_role` and install the driver specified by the URL.

## Opening a pull request

1. Apply **exactly one** label before merging:

   | Label | When to use |
   |---|---|
   | `breaking` | Public API change, backward-incompatible |
   | `feature` | New functionality, backward-compatible |
   | `fix` | Bug fix |
   | `dependencies` | Dependency version update |
   | `chore` | CI changes, refactoring, test additions, docs — anything that does not affect the public-facing package. Bypasses the label gate; excluded from the changelog and does not bump the version. |

2. When merging (squash), write a clear extended description in the merge dialog. That text — not the PR's opening description — becomes the changelog entry for this change. Leave it blank for `chore` PRs.

## Versioning and releases

Versions are derived from git tags; there is no version string in any source file. Releases are triggered by a maintainer publishing the standing draft release on the repository's Releases page. There is no automated commit-back to `main`.
