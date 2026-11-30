# Actions

Reusable GitHub workflows shared by Quantum repositories.

## Workflows

| Workflow | Purpose |
|---|---|
| `terraform-module-validation.yaml` | Runs the repo's own pre-commit hooks (terraform pinned from `.terraform-version`, tflint, tfsec, terraform-docs) plus a Checkov scan. |
| `terragrunt-validation.yaml` | Pre-commit for terragrunt-based repos; optional `changed_files_only` mode. |
| `strict-yaml-validation.yaml` | Strict YAML scan of a directory (duplicate keys rejected). |
| `semantic-release.yaml` | Runs semantic-release on the consumer's release stack; outputs `semver` (empty when no release was created). Optional `release_artifact` input downloads a same-run workflow artifact before releasing. |
| `update-source-reference.yaml` | After a package release, rewrite the package's `?ref=` pins in a target repository. Minor/patch → direct SSH-signed push; major → feature branch + PR. |
| `import-release-content.yaml` | Import a release asset: download, validate everything it adds or changes, update the version pointer and changelog, commit. |
| `copy-source-to-repo.yaml` | Sync the paths in a path-list file into a mirror repository and tag the version. |
| `repository-dispatch.yaml` | Send a version-carrying `repository_dispatch` event to a downstream repository. |
| `bump-version-pin.yaml` | Promote a content-only release: bump a pin key in the caller's versions file on a bot branch, open a PR whose body is a summary plus pointers, optionally enable auto-merge. One open bump PR at a time; a stale one is closed and replaced. |
| `merge-upstream.yaml` | Merge an upstream repository's default branch into the caller's with the standard release subject; push directly (pin-only merges) or open a PR; excluded paths stay as-is; conflicts fall back to a PR; an untouched bot PR is superseded. |

How the content release chain uses the last three, what is automatic and when a person still acts: [docs/content-release.md](docs/content-release.md).

Single-consumer automation deliberately stays in its own repository —
centralizing a one-off adds indirection without reuse.

## Consumption

Pin by tag, never a branch. Two conventions depending on the workflow:

- **Validation workflows**: use the floating major tag, e.g.
  `terraform-module-validation.yaml@v1` — patch and minor improvements
  arrive without consumer changes. These workflows receive no secrets
  and run with a read-only token, which is what makes a floating pin
  (and fork-triggered runs) acceptable for them.
- **Workflows that receive secrets**: pin an exact version, e.g.
  `semantic-release.yaml@v1.4.0` — new versions reach a consumer only
  through a reviewed pull request.

```yaml
jobs:
  validation:
    uses: armor/mdr-actions/.github/workflows/terraform-module-validation.yaml@v1

  release:
    needs: validation
    if: github.event_name == 'push' && (github.ref == 'refs/heads/master' || github.ref == 'refs/heads/main')
    permissions:
      contents: write
    uses: armor/mdr-actions/.github/workflows/semantic-release.yaml@v1.4.0
    secrets:
      GIT_TOKEN_BASIC: ${{ secrets.GIT_TOKEN_BASIC }}
```

## Versioning

Semantic tags (`vX.Y.Z`) plus a floating major tag (`v1`). Exact version
tags are immutable once published; `v1` is deliberately re-pointed to
each release — both behaviors enforced by a tag ruleset, so only
repository admins can move any of them. Breaking interface changes bump
the major version.
