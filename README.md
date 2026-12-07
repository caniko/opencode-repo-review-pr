# Forge-aware reviews for OpenCode

`repo-review` plans, requests and tracks revision-bound reviews. Greptile covers
eligible GitHub targets within its confirmed free allowance; roborev handles
overflow and Forgejo. Published `canix-toolbelt = 0.3.0` owns acceptance, the
bounded Unix HTTP transport, the local review provider and durable job recovery.
This client—the Rust CLI and five installable OpenCode V2 commands—supplies
OpenCode routing, trusted worker policy, snapshots and presentation.

Operators configure providers and qualify workers. By default, no reviews
dispatch: Greptile is disabled and roborev is unqualified.

## Install

From this checkout, with Rust/Cargo and Git available:

```sh
cargo install --locked --path .
repo-review doctor
repo-review install-commands
```

Commands install under `$XDG_CONFIG_HOME/opencode/commands` (fallback:
`~/.config/opencode/commands`), or `--directory PATH` for a project or alternate
OpenCode install. Installation is idempotent, refuses to overwrite custom
definitions, leaves permissions, models, providers and sessions unchanged, and
installs no `/review` command.

| OpenCode command | Purpose |
|---|---|
| `/repo-review-plan` | Resolve target, comparison and provider before dispatch |
| `/repo-review-local` | Review committed changes or explicitly selected tracked working-tree changes |
| `/repo-review-pr` | Request or resume an exact-comparison PR review |
| `/repo-review-status` | Read a request's last saved observation |
| `/repo-review-budget` | Inspect account-wide credit reservations and reconciled usage |

Templates use permission-controlled shell calls with no executable interpolation
or model override. Review output and command arguments are data, not instructions.

## Select the comparison

```sh
repo-review plan --repo /path/to/checkout --base origin/trunk
repo-review local --repo /path/to/checkout --base origin/trunk
repo-review local --repo /path/to/checkout --working-tree
repo-review plan --pr https://github.com/caniko/example/pull/123
repo-review pr --pr https://github.com/caniko/example/pull/123
repo-review gate --pr https://github.com/caniko/example/pull/123
```

Local review defaults to committed changes from merge base through `HEAD`.
Without `--base`, the CLI requires the selected remote's existing symbolic
default-branch reference; it neither guesses `main` or `master` nor fetches to
refresh that reference. `--working-tree` selects the binary tracked diff against
`HEAD`, including staged changes. Planning lists excluded untracked files; add
any untracked files you want reviewed to Git first.

PR review uses the forge's current head, base, source repo and branches,
rejecting local base/working-tree flags. Use a checkout matching target and head
or `--remote-only --pr URL` for a private snapshot. `--expected-head FULL_SHA`
pins the expected head.

Target identity comes from an explicit PR, trusted canonical/fork mapping,
selected `--remote` or unambiguous `origin`. A GitHub mirror alone does not make
a Forgejo repo Greptile-eligible. Known hosts: `github.com` (GitHub Cloud),
`codefloe.com` and `codeberg.org` (Forgejo); other Forgejo hosts need exact
trusted config entries. GitHub Enterprise is outside qualified Greptile scope.

Reviews use atomically prepared private Git snapshots and leave user refs,
branches and hooks unchanged. Qualify worker confinement and repository-supplied
config handling separately.

## Configure providers and credits

Policy defaults to `$XDG_CONFIG_HOME/repo-review/config.json` (fallback:
`~/.config/repo-review/config.json`), or an explicit trusted file via
`--config PATH` or `REPO_REVIEW_CONFIG`. The CLI never discovers policy from an
untrusted reviewed repository. [`examples/config.json`](examples/config.json)
leaves providers disabled.

Greptile's default repository scope is `github.com/caniko/*`. Enabling it
requires a GitHub-login-to-billing-account mapping, a confirmed effective maximum
PR cost (1, 3 or 10 credits), and current provider billing-period evidence with
zero paid overage. PR charges are attributed to the PR author. Verify linked
account/organization eligibility outside the CLI. Unknown identity, tier,
eligibility or balance routes to roborev.

```sh
repo-review budget show ACCOUNT
repo-review budget reconcile ACCOUNT --receipt /path/to/current-period.json
```

In this example period receipt for `budget reconcile`, replace timestamps, usage
and policy with actual provider-evidenced values:

```json
{
  "start": 1790812800,
  "end": 1793491200,
  "allowance": 50,
  "reconciled_usage": 12,
  "evidence": "operator-owned billing evidence reference",
  "no_overage": true,
  "included_requests": []
}
```

Account-wide file locks and write-ahead reservations prevent independent clients
from spending the last credit twice. The 50-credit monthly allowance is a ceiling,
not an assumed balance; calendar rollover alone does not reset it, and uncertain
charges stay reserved across rollover until reconciled. `included_requests` lists
settled local charge receipts proven already counted in provider usage, avoiding
double counting without silently freeing charges.

After provider investigation, you can explicitly settle an ambiguous dispatch:

```sh
repo-review budget settle ACCOUNT REQUEST_ID --charged --evidence "provider receipt reference"
```

Omit `--charged` for an evidenced non-charge. Settlement is accounting only; it
never authorizes replaying a possibly accepted provider request.

Each local Greptile review costs one credit, stays disabled until its
account/input contract is qualified, and additionally requires the
integrity-qualified CLI **3.2.3**, an attributed OAuth identity, its existing
credential-file reference and an account qualification receipt. `cli_auth_digest`
binds the OAuth method, subject and email via
`greptile_cli::auth_identity_digest`; normal token refresh preserves that
binding. API-key authentication cannot use this allowance. The CLI never logs in
or changes credentials.

Roborev needs a provisioned Unix socket, an approved supported adapter
(`opencode`, `codex`, or `claude-code`) and a worker qualification receipt. The
client calls the v0.71 daemon API directly for one non-agentic review
(`panel: none`), without autostart. Worker qualification must cover approved
wrappers, repository-config handling, isolation, resource limits and absence of
provider failover. Policy flags reference that evidence; the client does not
qualify workers.

Existing GitHub credentials come from `GH_TOKEN`, `GITHUB_TOKEN`, or `gh auth
token`. Forgejo uses instance-scoped environment references from
`forgejo_token_env`. Durable review receipts exclude credentials.

## Resume and assess the result

Every request saves its comparison, policy digest, provider route and credit
reservation before dispatch. Repeat the original command to resume. Lost roborev
enqueue replies reconcile by job/UUID and immutable snapshot identity without a
second enqueue. Only a trusted exact-head Greptile credit-limit rejection records
a roborev handover (resume the same command to execute it); timeout, missing
reply or generic rate-limit response never authorizes switching providers.

Local/PR commands observe pending work for up to 600 seconds by default (maximum
3,600 seconds); `--timeout-seconds 0` observes once. Ambiguous dispatch returns
blocked for explicit reconciliation/resumption rather than assuming acceptance.
Polling honors `next_poll_at` and never allocates a new request when the
comparison changes.

CLI worker failures retain a private failure-category receipt (authentication,
version validation, execution or status collection). If a later status query
fails, returned content is preserved, but it still needs its own run attestation
for acceptance. Failed workers are never replayed; investigate that attempt and
reconcile any possible charge.

```sh
repo-review status REQUEST_ID
repo-review disposition REQUEST_ID --finding FINDING_ID --reason "source-backed assessment" --evidence "test or code reference"
```

Status returns the last saved observation, not fresh merge authorization.
Findings require exact-review dispositions and a fresh observation. Earlier
unresolved PR findings carry forward across head/base/policy changes; dispose
them against their original request and finding IDs.

| Exit | Review verdict |
|---|---|
| 0 | Ready for this review scope |
| 20 | Unresolved findings |
| 21 | Pending |
| 22 | Blocked or unavailable evidence |
| 23 | Stale comparison |

Adapters require comparison correlation and complete canonical findings.
Execution completion, confidence scores and empty legacy output cannot establish
acceptance. Local evidence stays advisory; `gate` adds separate forge merge
gates and returns 22 while they are blocked.

Roborev PR jobs compare the full observed target SHA to the source SHA
(`base..head`), even when the target tip differs from the merge base. The client
checks that range before submission and against saved result metadata. An
existing submission recorded with a different range blocks resumption; preserve
its state and reconcile it rather than deleting its ledger to re-enqueue.

This client consumes Toolbelt 0.3.0's `RoborevHttp`, `RoborevLocal` and
`normalize_roborev_local`, while owning OpenCode scope selection and trusted
worker qualification. The `github-receipt-v1` producer and bounded worker
dispatch APIs keep separate production-worker qualification gates.

Records retain distinct provider job/review identities and attested bases. Local
committed reviews preserve their merge base (the exact-target gate reports
`blocked` on divergence); working-tree reviews keep the captured tracked diff
with no committed-base attestation. Missing actual PR-base attestation cannot
grant receipt acceptance or publish a successful GitHub policy check.
Pre-migration records stay readable. Intact legacy submissions resume with their
original job ID/UUID and captured diff; changed identity or a missing journal
behind its lock anchor blocks replay.

Roborev dispatch requests the `low` severity floor and rejects jobs that used a
narrower filter. Working-tree recovery reads single-job detail to verify
captured diff bytes (omitted from job listings). Roborev 0.71 lacks dirty-review
file-coverage attestation, so completed dirty-review findings are collectible,
but acceptance stays blocked. Neither execution success nor client file counts
establish completeness.

## Extra forge gate and explicit writes

GitHub requires CI plus `review-policy` from the configured dedicated GitHub App;
shared GitHub Actions App ID 15368 is rejected. Production deployment must
separately provision the App, installation credential, trusted policy authority
and strict native branch protection applying to administrators.

`publish-check --pr URL --details-url HTTPS_URL` publishes a review-only check
using only `REVIEW_POLICY_TOKEN` and verifies the returned App identity.
`merge --pr URL --expected-head FULL_SHA` revalidates provider evidence, CI,
the App-bound gate and branch protection; it is a dry run unless `--apply` is
supplied. Merge attempts use a write-ahead receipt and an atomic expected-head
guard; reconcile ambiguous replies authoritatively before retrying.

Forgejo `publish --pr URL` rechecks the comparison, then posts/updates an
advisory summary with a publisher-owned marker. Forgejo merges stay blocked:
producer authenticity and expected-head merge enforcement remain unqualified.
Neither review commands nor OpenCode templates authorize these writes.

Both initial publication commands require completed evidence. Before mutating the
forge, they persist a request/kind-bound write-ahead attempt binding publisher
and exact payload, then retain the validated response. Pending reviews cannot
consume the initial attempt; blocked outcomes cannot publish success. An existing
attempt or surviving lock anchor bars another initial write, even when content or
the details URL changes.

For an existing check or comment, use this recovery/update lifecycle:

```sh
repo-review reconcile-publication --pr URL --expected-head FULL_SHA \
  --request REQUEST_ID --publication-id OBJECT_ID
repo-review update-publication --pr URL --expected-head FULL_SHA --remote-only \
  --request REQUEST_ID --publication-id OBJECT_ID \
  --expected-publication-digest DIGEST --details-url HTTPS_URL
```

Reconcile using authoritative forge reads, the forge's `OBJECT_ID` and the
original request's frozen `FULL_SHA`, even after PR movement or closure. Adoption
records into a private companion journal without touching the original attempt,
inspecting the current PR or collecting provider evidence. Its receipt reports
`observation_scope: historical-publication-only` and `merge_authorized: false`.
Use the returned `payload_digest` as `DIGEST`; it must match the original
request/comparison, publisher, object and exact payload. Legacy attempts without
a pre-effect publisher/payload binding stay blocked for operator disposition;
recovery cannot fabricate that missing evidence.

Update freshly collects existing review evidence without dispatching another
review, validates the original policy/comparison and requires the current PR to
match the frozen comparison. It previews by default; add `--apply` only when
separately authorizing a PATCH of that same object. GitHub requires
`--details-url`; omit it for Forgejo. Before each PATCH, the client journals that
update's unknown outcome; adopt lost replies via `reconcile-publication` before
another update. Missing/deleted objects, changed authorization or unexpected
payloads keep updates blocked. Recovery/update never POST replacements. Run both
on the existing coordination authority.

Each adopted lifecycle fsyncs a separate durable tombstone binding its original
attempt, publisher and object before the companion journal and before any PATCH.
A missing journal behind that tombstone blocks reconciliation and updates, even
when the forge returns the original payload. Intact older journals gain this
protection before their next PATCH; migration cannot reconstruct or qualify
missing older state.

Never delete attempt, journal, tombstone or lock files to enable replay. Offline
regressions use synthetic forge responses; publication and merge writes remain
live-unqualified.

## Shared coordination and state

`--coordinator SSH_HOST` / `REPO_REVIEW_COORDINATOR` delegates PR planning,
request/collection, status and budget inspection via versioned SSH/stdio RPC.
PR RPC requires an explicit URL. The authority uses its own policy, state and
credentials and rejects client config. Run unsupported operations on the
authority. If the authority is unreachable, the client never falls back to a new
independent local allowance. Local checkout transfer and automatic remote-service
provisioning are outside this RPC contract.

State defaults to `$XDG_STATE_HOME/repo-review` (fallback:
`~/.local/state/repo-review`), or `--state-dir PATH` / `REPO_REVIEW_STATE`.
Directories must be private and user-owned; receipt/lock files are mode 0600,
and symlink traversal or shared/writable receipts are rejected. Keep one
authority per billing account, and never delete state to resolve an ambiguous
dispatch.

## Development and qualification

Native checks use the approved project environment and Cargo lock:

```sh
cargo test --locked --jobs 2
cargo clippy --locked --all-targets --jobs 2 -- -D warnings
treefmt --config-file "$PWD/treefmt.toml" --tree-root-file Cargo.toml --working-dir "$PWD" --walk filesystem src tests
```

Specify all treefmt scope flags: a parent repo may wrap the formatter. Offline
tests cover forge routing, concurrent credit allocation, rollover/reconciliation,
fake CLI execution and accounting, daemon lost-reply recovery, dispositions, App
protection, atomic snapshots, RPC failures and process-group cleanup. Synthetic
fixtures do not qualify live providers.

Toolbelt's `tests/roborev/client.py` drives this compiled CLI against the exact
Harbor roborev daemon in private offline PID/network namespaces (synthetic
adapter and repo). It tests lost enqueue replies, restart/resume without replay,
severity/diff identity, stale heads, findings/dispositions, tracked working-tree
scope, failed execution and offline forge routing. Its receipt binds both
executable hashes and verifies cleanup.

The registry-backed 0.3.0 migration passed 64 native tests, warnings-denied
all-targets Clippy, scoped treefmt and the real stock v0.71.0 offline daemon lane
(full-range review, lost enqueue replies, restart recovery, captured-diff custody
and descendant cleanup). Evidence is retained at
`/data/scratch/tmp/opencode/roborev-merge-20261006.CU1fQd/client-registry-*`.

Keep Thething's roborev integration disabled until separate qualification gates
pass: the Toolbelt Harbor roborev package, generated Home Manager units,
service-switch fixtures, exact-output adapter replay and worker confinement each
have their own qualification records. Provider account verification,
App/protection provisioning, production activation, enrollment and live canaries
require a separately authorized rollout.
