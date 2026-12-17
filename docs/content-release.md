# Content release: library to customer

How a change in a SIEM content library reaches `mdr-infrastructure-live-customer`,
what happens by itself, and when a person still has to act.

## The chain

1. A pull request merges to `master` in `siem-rule-library`, `mdr-kql-parsers`
   or `siem-schema-library`. The library's CI releases it and tells
   `mdr-infrastructure-modules`.
2. `mdr-infrastructure-modules` imports the latest release of every library, validates
   it, releases a new version, syncs it to `mdr-infrastructure-modules-customer` and tells
   `mdr-infrastructure-live-staging`.
3. `mdr-infrastructure-live-staging` opens a pull request that bumps the `xdr-content`
   pin in `azure/.template/versions.json` to the newest modules version. The bump is
   opened only if the modules release is content-only (see below).
4. The pull request runs Validation, the regression suite and `bump-guard`, and a person
   approves it. Once it merges, staging tells `mdr-infrastructure-live-customer`.
5. `mdr-infrastructure-live-customer` gets a pull request that merges staging `master` in,
   with the usual `Infrastructure-modules version X & content Y` subject. A person approves
   and merges it, and the repository releases.

Steps 1, 2 and the hand-offs are always automatic. Steps 3 and 5 are prepared by the bot
(`armorsa`), and a person approves both pull requests. The staging one then merges by
itself (see the switch below); the customer one is merged by the person.

## What counts as content-only

A modules release is promoted by the bot only when every file it changed, measured on
`mdr-infrastructure-modules-customer` between the old and new pins, is under one of the
paths listed in `bump-content-pin.yaml` in staging: rules, packs, threat hunting, parsers,
schemas, and their changelog and version-pointer files. Anything else, for example a
watchlist, workbook, playbook, automation rule or Terraform change, is left for a person,
exactly as today, and the run's summary names the files that put it out of scope.

On the customer side every merge arrives as a pull request, whatever it changes.

## When a person acts

- Every bot pull request: approve the bump on staging (it then merges by itself), and
  approve and merge the one on customer.
- A modules release that is not content-only: open the usual bump on staging by hand and move
  both `global_ref` and `xdr-content`, as before. Moving only `global_ref` leaves the bot
  stopped at `not-content-only` for every later release, because `xdr-content` deploys the
  whole content module (watchlists, workbooks and its Terraform included) at its own ref, so
  the non-content change would ship with the next content bump. The run summary names the
  files and says so.
- A template or terragrunt change on staging: it crosses to customer in the bot's next
  pull request, like any other merge.
- A merge conflict on customer: the bot opens a draft pull request whose merge commit contains
  the conflict markers. Resolve them on that branch, mark the pull request ready, and merge.
  A draft cannot be merged by mistake.
- The first value of a pin: the bot never sets a key that is absent.

## Merge order for the first rollout

`mdr-actions` first; its tags are made by hand (there is no release automation in that
repo), so after the merge tag the merge commit `v3.2.0` and move the floating `v3` tag to it.
Then the live-staging and live-customer pull requests, which reference `v3.2.0`; then the
modules pull request, whose import callers reference it too.

## The switch

| Where | Setting | Off (default) | On |
|---|---|---|---|
| staging | repository variable `AUTO_PROMOTE` | the bot's bump PR waits for a person to approve and merge it | auto-merge is enabled on the bump PR: it merges by itself once a person has approved it and Validation, regression and `bump-guard` pass; needs auto-merge allowed on the repository |

Auto-merge never skips the review: GitHub waits for the approval the branch rule requires.

Off is not "do nothing": the bot still runs and opens the pull request. To stop it entirely,
disable the workflow on the repository's Actions page.

Customer has no switch. Its caller does not pass `direct_push`, so every merge opens a pull
request that a person approves and merges. The reusable workflow keeps the input (off by
default); it lets the bot push a pin-only merge to the default branch without a review, and
it was decided not to use it for customer.

## The workflows

| Repository | Workflow | Does |
|---|---|---|
| `mdr-infrastructure-modules` | `ci.yml`, job `notify-staging` | sends the dispatch to staging after the mirror sync |
| `mdr-infrastructure-live-staging` | `bump-content-pin.yaml` | calls `bump-version-pin.yaml` here on dispatch, by hand, or after a merge to `master` that changes `versions.json` |
| `mdr-infrastructure-live-staging` | `bump-guard.yaml` | required check: a bot pull request must be a clean content pin bump; a person's pull request passes as-is |
| `mdr-infrastructure-live-staging` | `staging-ci.yaml`, jobs `content-version` and `notify-customer` | sends the dispatch to customer after every merge to `master` |
| `mdr-infrastructure-live-customer` | `merge-upstream.yaml` | calls `merge-upstream.yaml` here on dispatch or by hand |

Staging-only files never reach customer: the customer caller lists them in `exclude_paths`
and the merge keeps customer's copy of each.

## Reading a run

Every stop is a green run with the reason in its summary. On staging: `already-current`,
`below-floor`, `pr-open`, `not-content-only`, `no-content-change`, `no-base-tag`,
`no-current`. On customer: `up-to-date`, `pr-opened` and `conflict-pr-opened` (`merged` and
`not-pin-only-pr-opened` occur only with `direct_push`, which customer does not use). A red
run means something failed, for example a release tag missing on the mirror; the next
dispatch or a manual run retries.
