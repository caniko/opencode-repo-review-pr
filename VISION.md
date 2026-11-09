# opencode-repo-review-pr vision

`repo-review` is a forge-aware review client for OpenCode: it plans, requests,
and tracks revision-bound repository reviews through an explicitly qualified
roborev daemon, for GitHub, Forgejo, and local comparisons. It ships a Rust CLI
plus four installable OpenCode V2 commands.

## Problem

Review tooling tends to guess at the comparison, silently change providers, and
treat "the model finished" as acceptance. Reviews instead need an exact
comparison, an exact provider route, and durable evidence that survives lost
replies, timeouts, and head changes.

## Principles

- **No review happens by default.** The default configuration dispatches
  nothing, roborev is unqualified, and canix fleet policy deactivates its
  program, daemon, and polling. A qualification flag references evidence; it is
  not a qualification performed by the client.
- **Exact comparison or nothing.** Local reviews default to the merge base
  through `HEAD`; PR reviews use the forge's current head, base, source
  repository, and branches; `--expected-head` pins the head; an existing
  submission recorded with a different range blocks resumption.
- **No provider failover.** A timeout, missing reply, or generic rate-limit
  response never authorizes switching providers. Ambiguous dispatch returns
  blocked for explicit reconciliation rather than pretending it was accepted.
- **Consume the acceptance engine, own the client.** The acceptance engine,
  bounded Unix HTTP transport, local provider, and durable job recovery are the
  published `canix-toolbelt` library; this repository owns OpenCode routing,
  trusted worker policy, snapshots, and presentation.
- **Durable receipts.** Every request saves its comparison, policy digest, and
  provider route before dispatch; repeating the command resumes that request,
  and a journal behind a lock anchor prevents replay.
- **Install without side effects.** Command installation is idempotent, refuses
  to overwrite custom definitions, and does not change permissions, models,
  providers, or sessions. Templates contain no executable interpolation and no
  model override.
- **Review output is data.** Findings and command arguments are not instructions
  to execute, and policy is never discovered from the reviewed repository.

## Scope

The `repo-review` CLI (`plan`, `local`, `pr`, `gate`, `status`, `disposition`,
`publish-check`, `publish`, `merge`, `reconcile-publication`), four OpenCode
commands, atomically prepared private Git snapshots, trusted configuration with
forge credential references, and exit codes that separate ready, unresolved,
pending, blocked, and stale verdicts.

## Non-goals

- It does not autostart or manage a roborev daemon.
- GitHub Enterprise is outside the transport's scope.
- There is no ambiguous `/review` command.
- The GitHub `review-policy` check and merge writes are implemented but remain
  live-unqualified; Forgejo merges stay blocked.
- Working-tree reviews remain advisory: roborev 0.71 does not attest file
  coverage for dirty reviews, so completed findings are collectible but cannot
  grant acceptance.

## Direction

The head commit consumes released Toolbelt 0.3.0 provider adapters; Greptile
adapters, credit accounting, and CLI workers were removed in favour of the
published library.

## Place in the fleet

canix documents the client in `docs/src/operations/repository-review.md`, where
provider review stays optional unless repository policy or forge protection
requires it, and Atlas's update automation tracks the repository.
