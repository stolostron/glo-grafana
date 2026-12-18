# Global Hub Grafana branch policy

[ACM-51972](https://redhat.atlassian.net/browse/ACM-51972) seeded `main` from
`release-5.0` at `e4c4d1f55dabb96a53ec8211d1263d8ff892ac3c` to retain the 5.x
build configuration. Review and carry forward applicable fixes from
`release-1.8` before cutting the new release branches.

`main` is the integration branch for Global Hub 5.1 and 5.2. Keep `release-1.8`
as the GitHub default until `main` is protected, its PR checks are verified,
and maintainers approve the switch. The shared Prow fast-forward job uses the
GitHub default branch as its source.

- Open shared changes against `main`. Konflux runs both 5.1 and 5.2 PR builds.
- Cut `release-5.1` and `release-5.2` from the validated `main` commit. Prow
  advances them by fast-forward only. Keep changes to their build definitions on
  `main`; release-only commits can prevent fast-forwarding.
- Each release push publishes only its own image with the matching release
  metadata. `release-5.0` and `release-1.8` are not fast-forward targets; use
  explicit backports to those branches as needed.

## Protect long-lived branches

A repository admin should add an active GitHub branch ruleset targeting
`main` and `release-*` with **Restrict deletions** and **Block force pushes**
enabled, and no bypass actors. These rules leave ordinary fast-forward pushes
available to authorized release automation. Configure PR review and required
checks separately for `main` after the checks are verified; do not require PRs
on release branches that Prow must fast-forward directly.

## Enable release automation

Before enabling the repository mapping in `stolostron/acm-config`'s
`product/component-registry.yaml`, verify that both Konflux components and
build service accounts are configured, both PR builds pass, and
`acm-cicd-prow-bot` can update the two release refs under their branch rules.
After enabling the mapping, verify that Prow advances both refs without a
force-push and that Konflux publishes the expected images for each ref.
