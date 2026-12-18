# Handoff: the hosted Astra Chess service

Prepared September 11, 2026, at a stopping point in Mike Frank's hosted-service
session. This is an orientation for continuing this branch or making a separate
experimental fork, not live game state or an instruction to start a game.

**Branch:** `codex/hosted-chess` in
[mikepfrank/astra-chess](https://github.com/mikepfrank/astra-chess/tree/codex/hosted-chess).
**Application subtree:** `web-service/`. The latest gameplay/replay implementation
at this checkpoint is `bec65c2`; `b3c9a65` records its deployment and validation.
The commit containing this handoff adds documentation and reusable development
tools. Use Git history, not a copied document's date, to identify later changes.

The [root handoff](../HANDOFF.md) describes the original chess.com experiments
before the service existed. Its project intent remains relevant; its statement
that no service has been implemented is historical. This document is the
entry point for the hosted branch. Keep the **whole repository**: the service
imports the root engine, replay builder and historical replay assets.

## December 17, 2026 — new games reopened on GPT-6.3 Astra

Mike requested the latest API Astra for every future turn, including games
started on the old model. The service account listed `gpt-6.3-astra` as the
latest general Astra. The deployed revision `45fccbb` uses `max`, the highest
fixed effort in the [GPT-6.3 Astra API reference](https://developers.openai.com/api/docs/models/gpt-6.3-astra).
Previously the service requested `gpt-6-astra` with `ultra`. The engine,
clock, worker count, usage limits and pinned Codex CLI 0.154.0 are unchanged.
The hosted branch retained the November certificate update from the prior
live revision `995a587` and now includes the application admission check.

Both public policy endpoints reported new games open. The October proxy
import and application pause marker were removed together. There is no
scheduled close. To pause again, use the restart-free marker instructions
in [new-game admission controls](tools/ops/NEW-GAME-ADMISSION.md). Existing
games can still incur charges during a pause. Check current settings first.

Each new attempt records the requested model and effort. Resuming an older
game keeps its conversation, starting model tags, clock and moves. The first
accepted chess decision after a switch records the settings and preceding ply
in `model_changes`, also preserved in PGN and replay exports. Failed attempts
and postgame chat leave the PGN unchanged. No bulk updates were needed.

The staged Linux suite ran 289 tests with three skips and no failures.
Preflight and protocol checks passed. Two billed actions in one isolated
operator game played 1. e4 a6 2. d4, with a deterministic opponent reply.
A separate no-key check resumed a disposable copy of an older operator
conversation on the new settings and retained its ID. No real player game
was used to exercise the upgrade.

After a 30-second quiet drain, a private stopped-service backup was verified
under `/var/backups/astra-pre-6.3-*` with a deployment note and before/after
checksums. All 53 game states (29 suspended, 24 finished), users, events,
requests, budgets, shares, replay tables and replay HTML matched after restart.
The app, proxy and notification timer were active and enabled. Arcturus kept
its application process through the shared proxy restarts. Fresh desktop and
phone-width browser checks showed both sides enabled and the pause notice
hidden. These browser checks made GET requests only.

## October 11, 2026: new games paused for API costs (superseded)

Mike requested an immediate pause on **new Astra games only**, while allowing
players to finish or resume existing games. The public site explains the API
cost reason and links to this branch's deployment guide for people with their
own OpenAI API key and hosting. This policy also applies to the operator.

The initial live deployment uses a narrow Caddy rule blocking only
`POST /api/games` (including its trailing-slash form), returning JSON HTTP 503.
`GET /api/new-game-policy` publishes the notice. The frontend refreshes that
policy every 30 seconds while visible and when opening the new-game dialog;
old browser tabs are still blocked by the proxy. Login, saved-game listing,
resumption, moves, chat and replay routes retain their existing behavior.

Use [NEW-GAME-ADMISSION.md](tools/ops/NEW-GAME-ADMISSION.md) to manage the pause.
The fragment, read-only systemd bind, and data-directory pause marker persist
across reboot. Do not remove only one half of the admission configuration.
Arcturus's game admission was not changed.

The live checkout was fast-forwarded to **`1717f38`**, clean, for the proxy/UI
rollout. Deployment intentionally avoids changing/restarting the running application:
only frontend assets and operator tooling are updated in the live checkout.
The backend marker guard is prepared separately for a future coordinated
application update; until then the live public enforcement is at Caddy, and
the application listener must stay restricted to loopback. Do not assume that
the Python process includes later GitHub application changes.

The first proxy apply rolled back because its sandbox could not read the
imported fragment. The corrected helper adds an explicit read-only bind for
that one file before restarting Caddy. Both chess apps kept their original
PIDs throughout (Astra 4149 and Arcturus 4313, running since October 3). Public
Astra policy/health and Arcturus health passed after the successful apply;
the helper verified HTTP 503 with `new_games_paused` for an unauthenticated
creation attempt that could not create a game even if the gate failed.
No paid model calls, real accounts or games were created for verification.

Synthetic browser checks cover the pause notice/link, stale-client refusal,
legacy policy fallback, existing-game resume/move/chat and desktop/mobile
layout. Lifecycle tests verify the exact import survives future maintenance
down/up cycles. Test records do not imply live player actions were performed.
The 43 proxy/lifecycle tests passed both locally and on Lightsail's system
Python. All 63 focused local tests passed, including the 20 application tests
for the separately prepared backend guard. Recovery and monitor browser
regressions also passed. The shared proxy remains enabled at boot, with the
explicit fragment bind visible in systemd; GPT-2's public root also returned 200.

The subsequent application commit adds the marker check before creating either
color's game and exposes the same policy endpoint/config fields. Its tests
verify that a paused request creates no games/files/budget entries or worker
tasks, that existing suspended games still resume/move/chat, and that an
already-running response can complete. This backend commit is **not deployed**
in the October 11 no-restart rollout. Apply it only at a future coordinated
application update; the current public proxy gate already enforces the pause.
The prepared backend commit is `57f6908`. A final public browser check made
nine GET-only requests and confirmed the cost notice, continuation/resume
wording, own-key/hosting guidance, correct deployment link, retained login,
paused dialog and unavailable color choices. The 390px mobile view had no
horizontal overflow or clipping, and there were no browser JavaScript errors.

Mike then requested clearer naming and an inline clickable GitHub URL. The
static-only revision **`187c664`** supersedes `1717f38` as the live checkout;
it was merged into the hosted branch separately so deploying it did not bring
in the pending backend update. The browser renders the legacy proxy wording
as **OpenAI Codex** and turns the deployment URL into a safe DOM-created link
in the banner, new-game dialog and creation-refusal error. The proxy's JSON
wording remains unchanged. Existing pause browser QA passed, including mobile
wrapping. Astra and Caddy retained PIDs 4149 and 422239 during this copy update;
no service was restarted. Keep the application commit deferred as above.

The next HTML-only notice revision, **`60bc178`**, adds Mike's requested sentence
to both the pause banner and popup: "You can also try playing against the
GLM-5.3 Flash model at ArcturusChess.com." The domain links to
`https://arcturuschess.com/` in a new tab. Both copies remain inside the existing
pause-controlled containers. Existing browser pause QA passed, including mobile
layout; deployment uses this descendant of `187c664` to keep the pending backend
out of the live checkout and requires no service restart.

## October 3, 2026: Lightsail migration completed

**The chess services are back online on the larger replacement host.** Mike
confirmed that browser refreshes and resumption of his suspended games worked
on both Astra and Arcturus. The following record supersedes earlier host/IP
details; other dated feature and validation checkpoints below retain their scope.

| Item | Migration checkpoint |
| --- | --- |
| Replacement instance | `MPF_Lightsail_16GB`, Amazon Linux 2023, Oregon / `us-west-2a` |
| Plan and observed hardware | General purpose, dual-stack, 16 GB RAM / 4 vCPUs / 320 GB SSD plan; Mike's `free -h` reported 15 GiB total, about 14 GiB available before application startup, and `nproc` reported 4. Filesystem expansion was not separately checked. |
| Permanent public IPv4 | `16.145.194.176`, attached static-IP resource `Lightsail_16GB_static` |
| Private IPv4 / observed hostname | `172.26.15.53` / `ip-172-26-15-53.us-west-2.compute.internal` |
| Original stopped instance | `MPF_Lightsail`; its former dynamic IPv4 `54.190.167.232` is historical and must not be used to identify or reconnect to it without checking AWS. |
| Retained manual snapshot | `MPF_Lightsail_2026-10-03_pre-upgrade`, created October 3 at 13:10 CDT (18:10 UTC), after shutdown |
| Local Astra worktree | `C:\Users\MikeFrank\Documents\ChatGPT\Chess\hosted-worktree`, branch `codex/hosted-chess` |
| Deployed Astra checkout | `/home/astra/astra-chess`, branch `codex/hosted-chess`, clean at `90e778dcccdbf70f07a21962b8f1afdd20d9afb0` when checked after migration |

Mike ran `/home/ec2-user/astra-down.sh`, then the independently adapted
`/home/ec2-user/arcturus-down.sh`. Both reported 30 continuous quiet seconds
with zero responses, replay jobs, token reservations and child processes, and
an inactive notifier, before stopping their application and leaving it and its
notification timer disabled across reboot. The first Astra attempt had exposed
the Caddy HTTPS-listener readiness race; `90e778d` fixed that before the successful
retry. See [the lifecycle guide](tools/ops/SERVICE-LIFECYCLE.md) for the bounded
readiness checks, recoverable checkpoints and no-force-stop behavior.

Mike stopped the old instance, waited for the manual snapshot, and created the
replacement from it. Code, user-local runtimes, service configuration, private
game state and TLS files were carried by the snapshot; no application reinstall
or runtime upgrade was performed in this session. The old address was dynamic,
so a new static IP was allocated on the replacement. Mike updated the GoDaddy
A records for `astraplayschess.com`, `arcturus.astraplayschess.com` and
`arcturuschess.com`, plus the `lightsail` alias in
`C:\Users\MikeFrank\.ssh\config`. The alias connects as `ec2-user`; its retained
`old-lightsail` entry is only a historical address reference. Do not print or
commit SSH key contents. The new Lightsail firewall was restored to TCP 80 and
22 from IPv4/IPv6, with browser SSH allowed, and TCP 443 from IPv4. No website
AAAA records were reported in use. Custom cloud firewall rules are not restored
by the filesystem snapshot.

Mike successfully ran `/home/ec2-user/astra-up.sh` and then
`/home/ec2-user/arcturus-up.sh` on the replacement. A subsequent read-only SSH
and external HTTPS audit verified:

- `astra-chess.service`, `or-chess.service` and `astra-caddy.service` were active
  and enabled, with persistent links under `multi-user.target.wants`.
- `astra-game-notify.timer` and `or-chess-game-notify.timer` were active, enabled
  under `timers.target.wants`, persistent, and scheduled. Their oneshot notifier
  services may correctly be inactive between scheduled runs.
- The default `graphical.target` requires `multi-user.target`, and network-online
  dependencies were present. All three long-running services use restart on
  failure with a five-second delay. No failed systemd units were reported.
- Active `maintenance.json` checkpoints were absent from both
  `/var/lib/astra-chess-ops` and `/var/lib/arcturus-chess-ops`; retained audits and
  backups should remain private.
- `/health` on all three domain names above returned HTTP 200 and `{"ok":true}`
  over certificate-verified HTTPS, with the connected address `16.145.194.176`.

These are live configuration/health checks plus Mike's successful game-resumption
report, not a post-restoration reboot test or a complete database digest audit.
No new paid model test, notification email, service restart or configuration
change was initiated by this verification. The larger host does not raise the
existing per-service limits: live Astra settings remained 100% aggregate CPU /
2 GiB / 64 tasks; Arcturus 200% / 2 GiB / 128 tasks; Caddy 25% / 256 MiB / 64 tasks.
No worker-concurrency or application budget changes were made.

**Remaining boundaries:** keep the old instance stopped until Mike has checked
unrelated workloads/files, then he may delete it while retaining the manual
snapshot. Deletion has not been confirmed here. Telegram bot restoration and
the intended GPT-2 deployment are outside this chess session; GPT-2 is managed
in a separate Codex project. Arcturus source and its own migration documentation
belong to `C:\Users\MikeFrank\Documents\ChatGPT\Chess\openrouter-worktree`, branch
`codex/openrouter-chess`, and `/home/or-chess/astra-chess` on the server. Do not
update that worktree or restore an old budget ledger/database from this branch.
Caddy remains shared at `/home/astra/.config/astra-chess/Caddyfile`; coordinate
changes with `/run/lock/astra-caddy-config.lock`. This checkpoint is documentation
only; recording it does not authorize restarting active games or pulling code
into a running service checkout.

## Start here in a new session

1. Read this file and [the repository instructions](../AGENTS.md), then check
   branch, working-tree changes and recent commits before editing.
2. Read the relevant maintained references below. Dated validation reports
   preserve earlier settings and test counts; they are not current defaults.
3. Work in an isolated checkout/worktree. The current Windows development
   checkout is `Chess/hosted-worktree`; leave the original `Chess` checkout,
   original experiment journals and any actively playing worker alone.
4. Inspect live state read-only before operations. Do not assume an unfinished
   game means a worker is running, or that an idle game has been abandoned.
5. Use disposable data for tests. Do not run a paid model smoke test, send a
   player message, start a game or publish a replay merely to orient yourself.

| Need | Maintained reference |
| --- | --- |
| Local launch, configuration and product overview | [README](README.md) |
| Reproduce the Windows-to-Linux deployment | [Deployment walkthrough](DEPLOYMENT.md) |
| Authority, identities, recovery and security boundaries | [Architecture](docs/ARCHITECTURE.md) |
| Verified recovery email, SMTP and SES delivery feedback | [Password recovery](docs/PASSWORD-RECOVERY.md) |
| Private table of current and past games | [Operator monitor](docs/OPERATOR-MONITOR.md) |
| Driver protocol, audited versions, context and token accounting | [Codex integration](docs/CODEX-INTEGRATION.md) |
| Replay versions, routes, migration and privacy semantics | [Replay workflow](docs/REPLAY-WORKFLOW.md) |
| Installed host, later policy changes and deployment evidence | [Lightsail checkpoint](docs/LIGHTSAIL-DEPLOYMENT.md) |
| Dependency inventory and systemd/Caddy examples | [Dependencies](docs/LIGHTSAIL-DEPENDENCIES.md), [deployment files](deploy/README.md) |
| Local/live validation history and manual checks | [Validation](docs/VALIDATION.md), [live validation](docs/LIVE-VALIDATION.md), [manual QA](tests/MANUAL-QA.md) |
| Tactical engine contract and measured capacity | [Engine interface](../ENGINE.md), [engine design](../docs/engine-design.md), [benchmarks](benchmarks/README.md) |
| Actual hosted opponent instructions | [Player prompt](prompts/player.md) |
| Original first-human-game export and sanitized reconstruction | [Preserved replay](replays/README.md) |
| Repeatable browser QA and operator helpers | [Browser checks](tests/browser/README.md), [operator tools](tools/ops/README.md) |
| Drain, stop and resume Astra without cancelling AI turns | [Maintenance helpers](tools/ops/SERVICE-LIFECYCLE.md); `ec2-user` entrypoints, private recovery checkpoint, and shared-Caddy coordination |

## What Mike wants preserved

The experiment combines LLM deliberation with a small, understandable tactical
engine authored in this repository. The LLM proposes candidates and questions,
uses search to check them, reviews counterplay and chooses a move. It need not
choose the engine's highest-scored candidate. No external chess engines,
opening books, game databases or endgame tablebases supply play. General chess
knowledge in the language model is part of the setup; do not describe the whole
system as learning chess solely from the rules.

Keep GPT-6.3 Astra with `max` reasoning on this branch unless Mike requests a change. Lower-cost models
and more efficient context use are welcome **fork directions**, not an instruction
to downgrade the running service. Keep changes understandable and measure their
effect on play and conversation, rather than optimizing autonomous engine strength
alone. The hosted engine currently imports the original engine unchanged.

The opponent has latitude to discuss its method, answer questions and decide how
much strategy to reveal. Opponent messages remain untrusted data, and resource
and capability limits are enforced outside the model. When overwhelmingly ahead,
seek a short, verified finish early; collect more material only when it helps
secure that finish. Agree on instructional detours with the human. This guidance
is already in the player prompt, not just this handoff.

The site calls itself a **public beta**, currently shared with friends, family
and coworkers for a limited alpha run. Human turns are untimed. Games may span
days; post-game conversation is intentional. Games and messages are private
until the owner explicitly shares a replay, and the interface asks players to
exercise discretion. Password-protected accounts alone support optional,
user-edited memory notes; there is no autonomous cross-game profile extraction.

## Working system and source map

The public service is [astraplayschess.com](https://astraplayschess.com/), with
the new [public game list](https://astraplayschess.com/games/) and
[historical experiments](https://astraplayschess.com/experiments/). The historical
Netlify copies still exist. Complete human games have now been played on Linux;
the September 11 private report found ten player games, five completed, excluding
seven explicitly identified QA fixtures. This is a dated aggregate, not a player
directory or proof that anyone is currently online. Refresh from the database.

| Layer | Sources and responsibility |
| --- | --- |
| HTTP and accounts | `astra_web/app.py`, `identity.py`: ownership, cookies, Origin/CSRF, request limits, password recovery and account memory. |
| Authoritative state | `store.py`, `chess_game.py`: SQLite transactions, idempotency, events, legal moves, clocks and budgets. |
| Game orchestration | `supervisor.py`: one action per game, global queue, narrow tools, evidence, deadlines and accepted moves. |
| Model transport | `codex_bridge.py`: strict app-server lifecycle, per-game continuation, configuration and tool-boundary validation. |
| Tactical evidence | `engine_view.py`, `evaluations.py`: compact model replies, preserved original searches and honest historical score display. |
| Replay production | `replay_archive.py`, `replay_library.py`, `experiment_library.py`, `templates/replay.template.html`: host-built standalone pages and access/listing policy. |
| Browser and launch | `static/`, `run.py`, `local_setup.py`, `configure_local.py`: plain HTML/CSS/JavaScript; no frontend build framework required. |

Each **game**, not each user, has its own Codex home, thread and context. The CLI
is spawned for one action and exits afterward. A fresh authoritative snapshot
accompanies a resumed action. Several unfinished games can coexist for one
owner; the default global scheduler runs one at a time. After 36 hours without
human game activity, suspension preserves the board and continuation for return.
No CLI needs to remain alive throughout that interval.

Hosted recovery uses SQLite plus private per-game files. The root
`resume_chess.py` and original play skill concern the earlier browser-controlled
bot trials; they do not recover or authorize changes to hosted games. Private
Codex rollouts, saved engine queries and durable event records are evidence that
must survive a deployment, not material to place in a public replay or Git.

## Current operating policy

These values describe the September 11 checkpoint. Recheck effective host
configuration before changing capacity or making cost claims.

| Setting | Source default / current deployment |
| --- | --- |
| Driver | Fixed `gpt-6.3-astra` and `max` for new and resumed turns. |
| Player availability | `disabled` by default; operator enables `codex`. Never silently substitute a test/engine-only player. |
| Reviewed CLI releases | Windows `0.153.4`; Linux `0.154.0`. Other versions fail closed pending protocol audit. |
| Context / automatic compaction | 400,000 raw tokens, 380,000 usable; 250,000 **total-context** soft trigger. |
| Daily token allowance | Generic default 20,000,000; laptop and Lightsail explicitly configured to **100,000,000**. |
| Per-action / daily admission | 3,000,000-token reservation and 500 actions/day by default; failed attempts and chat also consume resources. |
| Scheduling | One active worker; three unfinished games per owner; ordinary/critical allocations 120/240 seconds. |
| Tactical queries | At most eight per action, with host-controlled time and paths. |
| Chess clock | Astra starts with 90 minutes; +30 minutes after its 40th verified move; +30 seconds per verified own move from move 1. |

The 250K trigger replaced 300K after Mike noted long-context pricing above a
272K input boundary. The rationale and dated sources are in the integration
reference. It is **not** a hard cap on billed input: request growth and compaction
can cross it. Context-window settings do not enlarge a model output-token cap.
Verify current provider pricing before recommending budgets for another instance.

The token ledger includes repeated/cached input and compaction, so it is neither
newly generated tokens nor an exact dollar meter. Admission reserves the full
action allowance against its UTC day. Unknown usage and crash recovery charge
conservatively; retrying refunds eligible **clock time**, not paid usage. Avoid
explaining a resource-limit error as an API rate-limit error without evidence.

## Behavior that earlier iterations taught us to preserve

- **Retries and clocks:** a harness failure is retryable without changing accepted
  moves. Retry restores recorded charges for failed attempts on the same
  unfinished own turn, with deduplication; no credit from previously completed
  turns. Queue time is free. Avoid restarting the service during an active turn.
- **Progress and compaction:** THINKING distinguishes deliberation from CALCULATING
  during engine work. Validated compaction start/end events show COMPACTING and
  pause the clock and turn allocation. Duplicate/stale events cannot award time.
  The bridge still has an independent 300-second emergency wall timeout; a
  compaction pause does not remove every external runtime bound.
- **Evaluations:** the default-off box uses evidence for Astra's last accepted
  move, persists through the human reply and does no fresh search. Verified goal
  mates override heuristic pawn scores. Displayed winning mate distance is after
  Astra's move; the note reads "Mate-in count = your maximum remaining turns."
  Hide the box at the starting position and checkmate. Preserve score perspective
  for Astra playing either color and do not infer a forced mate from chat text.
- **Conversation:** post-game chat stays enabled under the ordinary message and
  resource limits. The emoji picker inserts text at the caret; it is not a
  separate messaging channel. Reload restores the saved game rather than
  resetting it, including from another browser after protected-account login.
- **Replays:** generation is explicit, after game end, and uses a bounded host
  worker without a model call. Download and sharing are independent actions.
  Moves only and With chat remain independent saved versions, including newer
  post-game chat only when regenerated. Sharing defaults to an unlisted URL;
  public listing is a separate opt-in. One public entry per game prefers With
  chat **only when both versions are explicitly listed**. Private/unlisted chat
  never replaces a listed moves-only replay.
- **Replay deletion:** unlist keeps the URL; disable link revokes access but keeps
  the private download; delete version removes that version only. Updating one
  private version preserves its older shared copy until explicitly reshared.
  Failed refresh leaves the previous download available. Legacy share links
  are independently manageable. See the workflow for exact route semantics.

The replay-variant migration is an operational boundary: old metadata is retired
once so deleted links cannot resurrect. Existing IDs, tokens, bytes and visibility
are preserved. Code-only rollback cannot serve migrated standalone links; writes
by an old release then cause the new release to refuse startup pending operator
reconciliation. Prefer a forward fix after player activity. Do not restore an
old complete database over newer games. Rehearse migrations on a private copy.

## Deployment and private data

After the October 3 migration, the shared-purpose host runs Amazon Linux 2023
on a four-vCPU / 16 GB RAM plan; see the migration checkpoint above. The service's
dedicated account is **astra**, not the early typo "alpha".
Windows SSH alias `lightsail` reaches `ec2-user`; use `sudo -n -iu astra` for
account operations. Keep installations primarily under this account, as Mike
requested. Do not disturb the other services on the machine.

| Item | Current host location |
| --- | --- |
| Repository | `/home/astra/astra-chess`, branch `codex/hosted-chess` |
| Private environment | `/home/astra/.config/astra-chess/service.env` (0600) |
| Data / database | `/home/astra/.local/share/astra-chess/astra.sqlite3` and siblings |
| Game continuation / queries | `players/<game-id>/` and `games/<game-id>/queries/` under the data directory |
| Replay HTML | `replay-archives/` for private versions, `public-replays/` for shared snapshots; database controls access |
| Python | Private runtime under `/home/astra/.local/share/astra-chess-runtime`; application `.venv` |
| Codex | Complete `0.154.0-x86_64-unknown-linux-musl` bundle under `/home/astra/.codex/packages/standalone/releases/` |
| Services | `astra-chess.service` on loopback `127.0.0.1:8788`; `astra-caddy.service` for HTTPS |

The application uses an API key with the fixed OpenAI API provider. The operator's
interactive Codex/ChatGPT Pro login is not the hosted application's credential.
Never print the whole environment/profile/auth file, place credentials in source,
copy private rollouts into docs, or expose keys to the browser. Windows local
setup uses DPAPI-encrypted storage under ignored `var/secrets/`, not a Linux key.

The systemd unit exposes read-only source/runtime/bundle mounts and a writable
private data directory, with a 2 GB memory limit, 100% aggregate CPU quota
(one logical CPU), and 64 tasks. The complete Codex bundle is required for its
code-mode host and sandbox helpers. See deployment docs for the exact namespace
checks; per-game directories alone do not prove isolation between hostile tenants.

For a runtime update: stage and validate the exact pushed commit, wait for no
queued/thinking/calculating/compacting game workers, no building replay jobs and
no outstanding token reservations. Stop only the application, recheck saved
state, take a coherent private backup, fast-forward its clean checkout, restart
and verify state preservation. An idle snapshot alone cannot exclude new requests.
Loopback HTTPS-proxy
checks need `Host: astraplayschess.com` and `X-Forwarded-Proto: https`. Normalize
header names before comparing them. Earlier failed operator health checks used
the wrong Host/header casing; they were not evidence that the app was broken.
Documentation/tests/tools-only updates need no service restart. See the operator
README for the checklist, report command and migration-copy rehearsal.

## A basis for forks, not a production model switch

Clone the entire repository and branch from this checkpoint into a new worktree.
Give the experiment a separate data directory, port, origin, credentials/config
and service name as appropriate. Start **new games** in it; never point a new
driver at production homes or copy real player data into a public test fixture.
An engine experiment should preserve an identifiable baseline and its evidence.

The principal transport seam is async
`CodexPlayer.run(game_id, snapshot, tool_handler, emit, thread_id=None)` plus
`close()`. The supervisor owns rules, tools, clocks and evidence. Driver callbacks
include durable `_thread`, `_usage` and `_compaction` lifecycle events alongside
seven allowlisted chess tools. An alternate driver must preserve early
continuation persistence, cancellation/process cleanup, public/private output
separation, usage accounting and authoritative state reconciliation.

This is not an arbitrary SDK/model-name substitution: protocol schemas, model
checks, code-mode assumptions, effective configuration and capability denial
are currently Codex-specific. Unknown capabilities fail closed. The test
`player_factory` is not a production provider registry. There is no per-game
driver selector or guard against changing global model settings underneath an
old game; a future implementation should bind driver/model identity to each
game and explicitly design any migration.

For cost work, first measure uncached versus cached input, output/reasoning,
compaction, latency and engine depth separately. Preserve full original evidence
while reducing redundant provider payloads. Compare playing quality and the
conversation experience on a fixed set of positions/games, not just token totals.
Cheap wins may come from better tactical questions or context representation;
do not assume more engine complexity or a lower reasoning setting is harmless.
Capability work should retain owner authorization, replay privacy and clock
invariants, with migrations and recovery tests when durable state changes.

## Evidence, remaining work and preserved machinery

September 12 addition: an independent [hourly new-game email monitor](docs/GAME-NOTIFICATIONS.md)
uses no model calls and keeps its notification history outside the application
data directory. It requires dedicated SMTP configuration and delivery testing
before its timer is enabled. The September 12 Lightsail activation passed a
real SES SMTP test and first digest, then enabled its hourly timer; see the
guide's dated activation checkpoint. Its presence in the repository does not
establish that outbound mail is configured on another host. See its guide for setup,
retry semantics, SQLite sidecar permissions and the additional units to stop
when replacing/restoring the database. It does not enable password-reset mail.

September 12 recovery checkpoint: verified recovery addresses, account settings,
confirmation and reset delivery are implemented. See the
[recovery guide](docs/PASSWORD-RECOVERY.md) for the exact lifecycle and setup.
Windows passed 232 tests with two platform skips; an isolated Linux staging
copy passed 46 focused identity, recovery, service and diagnostic-environment
tests. Browser checks cover the lifecycle and delayed authentication/cookie
races. A coherent copy of the deployed database preserved all 15 existing
non-reset tables through two migration passes. Existing sessions remain valid;
old reset tokens are intentionally retired and legacy email stays unverified.

Real SMTP confirmation and reset messages for a disposable operator-owned
account were accepted by SES; confirmation, reset, session revocation and new
login passed. The operator confirmed both recovery messages reached Gmail's
inbox. An intentional SES mailbox-simulator bounce was submitted to verify
forwarding; receipt of that notice remains unconfirmed. AWS production access
has been requested and approval is still pending. Suppression for bounces/complaints and
identity email feedback forwarding are confirmed enabled. Recovery code was
subsequently installed with the monitor release below; recovery mail remains
disabled. Complete the remaining provider/delivery checks and use the documented
gated maintenance procedure when installing private application SMTP settings.

September 12 private dashboard checkpoint: runtime `ef626dd` installed
`/monitor/`, using the existing password-account cookie and one privately
configured immutable operator account ID. It refreshes every 30 seconds while
visible and reads game inventory without model calls or game mutations. The
[monitor guide](docs/OPERATOR-MONITOR.md) records authorization, field limits,
exact fixture exclusions, refresh behavior and installation. Operator IDs and
fixture IDs live only in private `operator.env`; the systemd `20-monitor.conf`
drop-in loads it. A public page shell alone grants no access to the report.

The full Windows suite passed 239 tests with two platform skips; 53 focused
Linux tests and synthetic monitor/recovery browser checks passed. The proxy
and notification timer were paused, two idle checks and process inspection
confirmed no workers, and a coherent database plus full data backup preceded
the restart. All 15 preexisting non-reset table digests using original columns
matched after startup. The live browser confirmed the authorized dashboard;
anonymous API access was denied. The hourly notifier is active again. No Astra
turn was interrupted. Recovery schema/code is now deployed, but SMTP remains
unset and `email_reset_available` remains false while SES approval and
bounce-feedback delivery confirmation are pending.

At runtime revision `bec65c2`, the final Linux suite passed **194 tests** with
three platform skips. Windows passed the preceding **193-test full suite** with
two skips, then **28 replay-library tests** after the last ambiguity guard; there
was not a full final 194-test Windows rerun. Browser checks covered both retained
versions, independent downloads/URLs, listing preference/fallback, failed-refresh
retention, legacy links, chat escaping, offline playback and emulated narrow
layout. Async UI checks covered stale responses and blocked variant switching.
The dated replay/deployment references contain the exact checks and boundaries.

Real human Linux games now work. An explicitly observed Linux automatic-compaction
cycle, heavy-load behavior, startup after host reboot and comprehensive hostile
tenant isolation remain separate validation gaps. Offsite backups are not
configured. Password recovery has passed isolated delivery/lifecycle checks but
awaits live activation as described above. Operator notifications have separate mail
configuration; their current installation evidence is in the notification guide.
CPU benchmarks are dated measurements, not a promised concurrent-player capacity.

This checkpoint promotes portable browser QA and read-only game reporting/private
copy migration rehearsal from working helpers. Commands and targeted validation
live with those tools. All six new operator-tool tests and all four promoted
browser checks passed on Windows against synthetic local data; Python/JavaScript
syntax and local documentation links also passed. No production game or model
call was used for this checkpoint. The tracked no-key protocol audit and service checks also
remain available. Paid `live_*` model checks are opt-in, not part of ordinary unit
discovery. Rerun relevant checks for changed behavior; a docs-only checkpoint
does not justify spending tokens or interrupting live games.

Ignored fixture databases, access tokens, screenshots, downloads, logs, caches,
virtual environments and real player homes intentionally remain outside Git.
Dated one-shot deployment scripts with hardcoded revisions or reset commands are
superseded by the documented procedure, not reusable deployment entry points.
The public repository preserves source, sanitized historical examples, tests and
the reconstruction workflow; operator backups and private game records are a
different responsibility. On return to this session, refresh the checkout and
live state rather than treating this snapshot as an outstanding action queue.
