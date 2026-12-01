## Binding Ptah hardware-and-Node workflow correction — 2026-10-22

**This is the controlling roadmap decision.** Earlier E07 roaming/permanent-forwarding language remains historical engineering context, **not** a prerequisite for using Ptah, declaring the tested standalone E07 work complete, or starting Prime OS integration.

**Build products now; run genuinely hardware-dependent tests when their planned hardware is available.** Required future computing resources (including GT502, GDX Spark or another designated Node) are deliberate roadmap dependencies, not unexpected blockers, missing approvals, or a reason to invent distributed-computing infrastructure.

| Stage | Work | Resources | Disposition |
| --- | --- | --- | --- |
| 1 — Design and development | Architecture, source code, UI, integrations, artifact and interface contracts | Existing KRATOS or ATHENA | **Proceed now** |
| 2 — Ordinary validation | Unit/integration tests, existing-machine builds, debugging, bounded physical checks | Existing machine with necessary local capability | **Proceed now** |
| 3 — Planned hardware-dependent validation | GPU-intensive jobs, large local models, specialized workloads, tests explicitly requiring future compute | Designated future GT502, GDX Spark or other planned Node | **Defer only that test**, preserve the evidence gap; keep development moving |
| 4 — Target deployment | Operate and qualify the product on its intended dedicated hardware | Designated deployed Node | **Schedule against that hardware**, not as a present Ptah-access gate |

**Task-specific machine capability reporting (not a Ptah permissions engine):**

- `READY`: the selected Node has what the current task needs; execute on that Node.
- `CAPABILITY_MISSING`: the selected Node lacks an executable, feature or connection the *current task* requires. Report what is missing for that operation, offer other available choices where appropriate; do not disable the workspace or pretend to succeed.
- `PLANNED_HARDWARE_DEPENDENCY`: this exact workload/test intentionally waits for a documented future device or compute upgrade. Record which future Node and what test is deferred. This is **not** a fault or a reason to block code, other tests, other Nodes or Prime OS design work.

Each Node remains independent: local-first tools stay usable, KRATOS need not rely on ATHENA, ATHENA need not rely on KRATOS, and neither needs a continuously running remote forwarder to be a Ptah workspace. Use Oracle only when the caller actually selects a remote-machine action. Do **not** add a relay, central compute scheduler, always-on forwarding daemon, external Railway service, Ptah approval layer, or extra user/agent login to compensate for already-planned hardware.

**E07 scope resolved:** E07 native Control/Node source is merged; physical KRATOS E02 dispatch → ATHENA A05 completion and existing worker restart/readback are verified for the tested configuration. An Oracle-carried on-demand remote session has been exercised. Fully unattended cross-network packet forwarding is **not** demonstrated; this is an *optional distinct transport capability if specifically requested*, not an unfinished critical-path E07 requirement and **not** automatically a planned-hardware dependency. If a particular task explicitly needs it, report `CAPABILITY_MISSING` for that requested mode rather than inventing another backend. Normal Ptah and each independent Node remain available.

**Sequence:** E06 DONE; E07 tested/merged standalone scope DONE; F01–F03 standalone foundations MERGED. **Proceed to Prime OS integration LAST** for the OS-owned features F04–F07, starting with architecture/contracts and ordinary tests on current hardware. Defer **only** identified hardware-dependent qualification to the hardware roadmap; do not implement Prime OS boot/kernel/update/desktop facilities inside Ptah. Knights is entirely outside this work.

This section supersedes older descriptions of unattended E07 roaming or future GPU compute as universal blockers. Keep earlier evidence accurately labeled, but never turn optional enhanced qualification into a new permission or workstop requirement.

---

## Consumer-workflow clarification — Hardware Studio / Cookpit / Creative Studio (2026-10-22)

**Scope:** This is a private **consumer-workspace mapping**, not a new Ptah milestone or an extra Ptah login/release condition. The definitive integration note is [Hardware Studio / Cookpit / Creative Studio Ptah mapping](planning/HARDWARE-STUDIO-COOKPIT-CREATIVE-STUDIO-PTAH-CONSUMER-MAPPING-2026-10-22.md).

- **Hardware Studio** owns its Product Graph, electrical/mechanical CAD/EDA correctness, manufacturing BOM/Gerber/CPL/STEP outputs and G1–G5 acceptance. Its roadmap records **C0 Cookpit intake as READY but not yet registered/active**.
- **Cookpit's existing five rotating supervisors** coordinate and prove engineering implementation once a Hardware Studio-specific profile and canonical registry entry are actually qualified. Cookpit does not become a CAD designer or new product Director.
- **Creative Studio** already owns 3D PBR/cinematic presentation rendering and its own scene/execution Director. Hardware Studio's V1 handoff of **read-only, revision-pinned real CAD-derived geometry** into Creative Studio is a future integration proof, not completed and not required for G1 or manufacturing release.
- **Ptah** supplies neutral persistent workspace/Activities, hosted tools, execution, sources, artifacts and evidence for whatever supported Facilities are available. Ptah does not implement a competing CAD/rendering tool or decide job intent; work on KRATOS can remain local, with ATHENA optional when particular compute/execution is needed. The generic Ptah workspace is usable independently of any E07 unattended forwarding limitation.
- Preserve Ptah public neutrality and the project-owned Director boundaries. If a real consumer run uncovers an absent **generic workspace capability**, track that precisely; do not widen Ptah's programme based on untested integration assumptions.
- **Prime OS F04–F07 integration remains LAST**. This addendum changes no E07 physical-proof status, security policy, node control or production activation.

## E07 Oracle-first physical remote execution verified (2026-10-21)

**Ptah PR #157**: existing Oracle RPC carried opaque native TLS byte
batches between loopback-only KRATOS Control and ATHENA Windows Node.
Real E01 handshake, E02 native Reservation/Lease/Dispatch and native
A05 process COMPLETED (exit 0), matching durable dispatch and attempt
IDs, both SQLite integrity checks OK, independently matched stdout
digest. Corrected E02 lease expiry to start after transport TLS
handshake. Node ACK remains liveness; Control effect witnessing stays
separate. The Windows binary was compiled by hosted GitHub workflow.

**Native on-demand roaming transport VERIFIED.** This test required
an active Oracle caller to exchange packet batches. Do not claim
autonomous/unattended permanent roaming forwarding or silently
install a third-party relay. Unsupported raw TCP tunnels must not be
invented. The pre-existing persistent ATHENA worker is independent
and untouched. The Ptah-space PR #157 is **MERGED** as
`9375b8f9fac9a429df38510d101c002e4228ba0b` (2026-10-21).
That repository promotion is not a Ptah workspace login/Grant/access gate.

No Railway, Knights, firewall, public port, host-network or extra
account changes. Retire the earlier PR #155 relay direction as
superseded; preserve dated historical observations for audit.
Prime OS integration LAST.

---

## E07 roaming correction — ATHENA travels (2026-10-21)

**Binding requirement:** E07 native E02/A05 must operate when ATHENA is away
from KRATOS, on unrelated home, hotspot, work or mobile networks.
The successful seventh LAN dispatch establishes actual native execution
but is NOT cross-Internet, NAT traversal or ATHENA roaming proof.
Do not certify E07 roaming from an equal-subnet test.

**Ptah-only implementation:** [Ptah-space PR #155](https://github.com/jaydumisuni/Ptah-space/pull/155)
(commit 00083094a1f992c0f87870b540181d119e04abe7) adds a small opaque
outbound TCP rendezvous relay, outbound Control and Node sockets, and
backward-compatible direct LAN mode. Existing TLS 1.3 mutual
authentication remains strictly end-to-end; the relay cannot grant
permissions, select A05 work or forge completion evidence. ATHENA's
Node worker can be configured with a public relay endpoint instead of
a fixed private KRATOS IP. Linux/Windows native artifact build CI was
added. KRATOS complete Rust workspace tests, relay mTLS transport tests,
affected strict Clippy and A01/Phase0C checks passed locally.

**Not yet claimed:** PR #155 source has not necessarily merged; a
globally reachable TCP relay has NOT been provisioned, Windows Node
replaced or an ATHENA-off-LAN E02/A05 effect physically verified. Those
are the remaining *transport deployment/roaming acceptance* steps,
not Ptah-side login, Grants or permission gates. Normal workspace
operations remain available during an E07 relay transport outage.
Do not overwrite the working ATHENA scheduled-task config before the
new relay and Windows binary are independently reachable and verified.

**Boundaries:** Only Ptah code and Ptah roadmap changed. Knights,
Oracle configuration, ATHENA Wi-Fi and existing services untouched.
Prime OS integration LAST after the roaming requirement is met.

---

# Ptah Space — Detailed Implementation Roadmap

Status: historical delivery roadmap with the 2026-10-19 Knights/Ptah owner correction below controlling current runtime access; runtime implementation is authorized, and Ptah has no independent caller admission.

Version: 1.1.0

Recorded: 2026-07-21

## E07 final physical native execution — 2026-10-21 (latest)

**E07 post-restart runtime gap CLOSED on the existing Ptah configuration.**
After ATHENA and KRATOS returned to the same LAN, a technical
`UnknownCA` mismatch was resolved using ATHENA's already-existing
Ptah certificate backups (private-key match and KRATOS Node enrollment
fingerprint verified). Only ATHENA's Ptah worker configuration changed,
with rollback saved; only its own scheduled worker was restarted.
KRATOS's native Control then sent E02 frames to ATHENA, and ATHENA
executed the selected harmless A05 `cmd /C echo` command **after restart**.
Control and Node SQLite journals both have seven matching dispatch/attempt
records, exact Node/fence 7/generation/epoch/digest match, SQLite integrity
`ok`, and the Node records completed/exit 0 and an independently matched
stdout digest. Control correctly remains sent_unconfirmed rather than
fabricating a second effect witness. Details: CURRENT_STATE.md.

**Programme E finishes at E07 in this roadmap. E08 is not defined.**
Do not invent a new E08 gate or mislabel the earlier E07 post-restart
gap as a separate milestone. E06/E07 and F01–F03 are complete for
their documented, tested standalone capabilities. Prime OS integration
remains the final stage, via Programme F's OS-owned F04–F07.

Ptah is only the shared workspace; caller selects execution;
Oracle transports between machines. Technical limits are per-operation
facts, not permissions or blanket workspace blockers. No Knights work.

---

## Current E07 native remote operation — 2026-10-20

Native E02 reservation/lease/fence plus remote A05 execution are implemented
and merged in Ptah-space PR #153 (commit de627797). The exact Windows
SQLite-build dependency fix is merged as PR #154 (commit c2c0a1d).
Both current Rust and historical scaffold tests passed.

KRATOS Control journal and ATHENA native Node journal contain **six exactly
matched E02 dispatches / local A05 completed attempts**, with matching
fence, generation, epoch and exit_code=0 on each Node record; both SQLite
integrity checks pass. ATHENA's scheduled native Node worker restarted
unattended after a deliberate process termination and continued its
bounded retry loop. These are actual physical-machine achievements, not
mocked execution or permission approvals.

Do not fabricate a post-restart remote effect: the latest verified completed
dispatch preceded worker restart (13:28 vs 13:36 local time). A subsequent
listener failed TCP reachability because ATHENA changed to 192.168.1.155
and KRATOS Control was on 192.168.238.52; no new E02 session completed
over that split LAN. This requires a real reachable route to validate
post-restart end-to-end execution. It is **not a workspace access gate**,
does not involve Knights, and does not constrain unrelated Ptah capabilities
through Oracle. Native Control is on-demand; Windows Node stays persistent.
No new Ptah login, Grant or task-approval step is introduced.

E06 DONE; F01–F03 MERGED. Prime OS integration LAST. Historical E07
E01-only notes below are superseded by this measured native execution
checkpoint.

---
## E07 physical KRATOS–ATHENA E01 link verified — 20 October 2026

**New evidence, superseding older statements that no real two-host E01
transport had been demonstrated:** Ptah-space PR #152 MERGED at
`1f39acec718acebb48b7fba3ed614762e0e91b85`. The actual Rust
`ptah-enrollment-gateway` ran on KRATOS Linux, and a new Ptah-protocol
Python 3.10 client connected from ATHENA Windows over private LAN:
mutual TLS **1.3**; canonical NodeHello/HelloAck; three heartbeats,
Close; then a second successful E01 connection with two heartbeats.
A changed canonical Node ID was rejected, and omitting the TLS client
certificate produced `TLSV13_ALERT_CERTIFICATE_REQUIRED`. The
repo-only test certificates, listener, setup files and both host test
directories were removed. No OS, Windows installation, firewall, other
services, Knights code or Prime OS settings changed. All 35 Python
client tests and 16 protected hosted PR workflows passed.

**Qualification boundary:** this is an actual physical two-host
**E01 connection/heartbeat acceptance**, using temporary test-only TLS
enrollment. It is NOT a persistent production deployment and does not
prove cross-host E02 Lease/Fence dispatch or remote A05 process effects.
`ptah-node`'s Rust CLI still has a connection-configuration placeholder;
the new client is a portable E01 wire peer. Any further production
native-execution work is a distinct *optional capability*, NEVER a
condition for Ptah workspace access, and cannot turn into a second Ptah
user login, approval, per-tool Grant or task selector. Oracle is
external machine transport. **Prime OS integration remains LAST.**

---

## E07 + shared Ptah runtime source closeout — 2026-10-20

The agreed standalone implementation sequence has now been delivered
through protected main: E06 PRs #137/#140; F01–F03 merged source branches;
E07 native optional integration PR #138 at
`982210d25c15e5a1c69d9c2f2a318e096e4d9309`; shared workspace
correction PR #150 at `aa413dc3140fbd8a5273c8870eb06d17be51080c`.

The old exact-predecessor CI conflict was corrected through PR #151
(`7c6080964768732b9166bbb1d7233b0ad11cae78`) using a separate
actual current-head Rust/Python/native/browser test and a read-only
trusted-base integrity check. Six prior baseline/security checks remain
required and strict GitHub branch protection remains enabled. Historic
phase workflows remain unchanged for their original evidentiary purpose.

Ptah does not decide task authority or create additional logins/Grants.
The caller chooses the operation; Oracle provides external transport.
Actual technical failures apply to the affected capability only.
Optional two-host native deployment tests are not yet proven and must
not be misrepresented, but **do not block Ptah workspace operation**.
No Knights implementation touched. **Prime OS integration LAST.**

## E06 empirical reliability evidence (non-blocking) — 2026-10-20

Two follow-up checks were performed, not merely documented: independent
authenticated Oracle transport calls to KRATOS and ATHENA with matching
test digest, and a later Oracle invocation reopening and reconciling
E06's physically persisted journal. A 44-attempt real NVMe (ext4)
worker stress test included 22 SIGKILL interruptions and recovered
23 contiguous durable records with SQLite integrity `ok`; two
disposable schema/reference corruption tests correctly failed closed.

**E06 is DONE.** This evidence closes the specifically requested
bounded live-session readback and physical process-crash checks.
A deliberate network outage or mains-power failure was not performed
and is not an E06 workstream/permission gate. No production service,
Knights system or Oracle configuration was changed; ordinary Ptah
operation cannot be held pending such optional reliability experiments.
Details: CURRENT_STATE.md, E06 physical-host reliability evidence.

## E06 completion interpretation — no workspace blockers (2026-10-20)

E06 implementation is **DONE**: durable offline queue, crash-safe journal
integrity, stored reconnect reference/generation comparison and
uncertain-effect classification are tested and merged into Ptah main
(PRs #137 and #140). No remaining E06 authentication, reconnect,
physical recovery or production sign-off is an entry prerequisite to
use Ptah or any other available capability.

Optional live reconnect testing observes recovery of an existing
transport/session; it does **not** introduce Ptah credentials, approval,
owner enrollment or per-tool Grants. Optional physical crash/power
recovery tests determine what reliability guarantees a specific
deployment can truthfully advertise. They do not deny general workspace
use and must not be marked "BLOCKED" dependencies for other tasks.
Technical impossibility or inconsistent/unknown effects are accurately
reported for the affected operation, not promoted into policy vetoes.

Continue optional E07 native execution and F01–F03 standalone engineering,
then integrate Prime OS last. Do not modify Knights.

## 2026-10-19 owner correction — Knights-only security, Ptah is an open workspace

**Controlling architecture for all current and future Ptah work** (supersedes
conflicting historical owner/Grant/approval language below, which remains
as background contract and audit history until its runtime migration is
complete):

- **Knights is the sole security/cybersecurity department.** Only the trusted
  ingress decides initial admission. Knights is still under construction.
  During development Ptah remains openly usable by its reachable callers;
  do NOT invent a temporary Ptah login, user role approval, per-agent
  enrollment, per-tool Grant, provider-specific approval or deployment-identity
  gate merely because Knights has not been finished.
- **Ptah is one shared workspace**, never a transport, a security/permission
  authority, an AI scheduler, a task selector, an owner approver, or an
  independent policy decision point. Once the trusted ingress has admitted a
  human or AI, Ptah must provide the requested available tool or explain
  the real technical failure. Every caller has the same workspace capability
  model; Hunter, ChatGPT, other AIs and humans require no second Ptah admission.
- **Oracle is only authenticated machine transport** (KRATOS, ATHENA,
  Nodie and other enrolled nodes); Oracle does not select tasks or approve
  users. A transport restriction must not be implemented as a Ptah decision.
- **Caller decides** the work, tool, timing, and next action. Ptah neither
  denies a task because a policy committee was not asked nor silently
  substitutes other tools.
- **Mechanical invariants survive:** exact workspace/record identity and
  ledger consistency, process ownership and generation fencing, session
  coordination, actual installed runtime compatibility, resource budgets,
  bounded IO, audit evidence, licence/provenance integrity, and actual
  technical errors. A stale handle, unavailable binary, failed network
  call, bad package or exhausted device is a technical fact, NOT a Ptah
  authorization verdict. Never forge an approval record or expose another
  workspace by an accidental record-routing mismatch.
- Historical A06/D02/D03/D05 membership, Grant and owner-reference schemas
  may remain as durable provenance formats. They must not become **new caller
  permission prerequisites** for ordinary shared workspace operations.
  Frozen exact-head historical CI proves its historical baseline only, not a
  mandate to retain a production access lock. Test the new operational path
  independently rather than changing or falsifying historical proofs.

**Implementation closure checklist, independent of production acceptance:**
Ptah-space #147 (agent-neutral Search descriptor and CLI), #148 (A11 browser
runtime compatibility), #150 (D02/D03/D05 workspace runtime no second Grant,
headed browser caller opt-in). Global architectural correction #149.
No single component alone proves all providers are deployed. All reachable
capabilities should remain usable while optional production-native E07 is
being separately qualified. New runtime functionality must never wait for
Prime OS integration.

**Priority order**: finish standalone E06 offline/reconnect reliability;
finish optional native E07 capability/host tests without blocking normal
Oracle-backed Ptah work; finish standalone F01 packaging, F02 hardware
inventory/device rules, F03 virtualization/recovery; **integrate Prime OS
LAST**. Prime owns kernel, boot/install, updates, encryption and desktop;
Ptah only integrates with Prime, never develops a competing OS.

## 1. Purpose and authority

This roadmap converts the Ptah Master Plan into dependency-ordered, evidence-gated implementation work.

It does not authorize runtime work by itself. Runtime work begins only after:

1. this accepted roadmap and Master Plan remain authoritative;
2. physical pinned-host evidence is produced, reviewed and durably retained;
3. the Phase 0C closure consistency review passes;
4. ADR-0033 is accepted;
5. `CURRENT_STATE.md` explicitly states `Runtime implementation: AUTHORIZED` in the same reviewed closure change.

## 2. Status vocabulary

- `PLANNED` — placed and defined but not authorized.
- `READY` — prerequisites and authorization are satisfied.
- `ACTIVE` — implementation is in progress at an exact branch/commit.
- `BLOCKED` — a named external or prerequisite condition is open.
- `IN REVIEW` — source and behavior are being reviewed.
- `FROZEN` — reviewed checkpoint is pinned.
- `PROVEN` — required positive, negative and recovery evidence passed at the frozen checkpoint.
- `COMPLETE` — proven and merged/released where required.
- `PARKED` — intentionally outside the active release path.

## 3. Universal work-package gate

Every implementation work package must record:

- exact requirement and Master Plan section;
- frozen WP01–WP14 contracts consumed;
- dependencies and upstream commits;
- public/private boundary;
- source and licence inventory;
- implementation repository, branch and exact commit;
- positive tests;
- negative/adversarial tests;
- disconnect, restart or recovery tests where applicable;
- exact Provider revision and Generation evidence;
- retained logs, Receipts, reports and Artifacts;
- limitations and unsupported cases;
- operation effect class, exact precondition, upstream Knights ingress provenance and mechanical Provider/process lease boundaries (never a second Ptah caller approval/Grant gate);
- Object/reference materialization state, schedule kind/timing mode, partial-output and result-state evidence where applicable;
- explicit resource, Provider and product limits with no silent semantic scope reduction;
- reviewer outcome;
- next dependency.

No package is complete because code exists.

## 4. Programme critical path

```text
P00 Master-plan closure
  → P01 Physical-host and ADR-0033 closure
  → A01 Contract/runtime scaffold
  → A02 Node identity and ledger
  → A03 Activity runtime
  → A04 PTY + Workspace
  → A05 Object store + transfer
  → A06 Git + OCI + Browser + archive decomposition
  → A07 checkpoint/recovery
  → A08 exact-head Online Alpha acceptance
  → B Object World
  → C Firmware and Device
  → D Full Workspace
  → E Distributed Ptah
  → F OS-ready foundation
```

Adapter work may proceed in parallel only after the identity, ledger, Activity and Provider substrates it consumes are proven.

# PROGRAMME 0 — Plan, evidence and implementation authorization

## P00 — Master-plan authority closure

Status: COMPLETE — accepted through Phase 0C-16 and ADR-0034.

Deliver:

- recovered requirement and decision ledger;
- complete `MASTER_PLAN.md`;
- this detailed implementation roadmap;
- WP01–WP14 and Phase 0C reconciliation matrix;
- machine-readable plan index;
- durable AI/chat handoff;
- repaired README, memory protocol, decision index, progress and current-state records;
- accepted plan-authority ADR.

Proof:

- every product scope area maps to a frozen contract, a planned work package or an explicit parked item;
- every roadmap package maps back to Master Plan scope;
- no runtime claim or authorization is introduced;
- recovery order lets a new chat identify the exact state and next action without conversation history.

Exit gate:

- reviewed and merged master-plan closure package.

## P01 — Physical-host and ADR-0033 closure

Status: BLOCKED on access to the exact physical host.

Deliver:

- proof-eligible report from Ubuntu Server 24.04.4 amd64 with kernel `6.8.0-136-generic`;
- exact host capability report;
- exact installed package/version/architecture inventory;
- exact local APT package-artifact and source-index digests;
- clean exact `Ptah-space` commit binding;
- independently verified durable bundle;
- explicit host, package, artifact and retention review acceptance;
- Phase 0C closure consistency review;
- ADR-0033 status changed from proposed to accepted;
- explicit runtime authorization in `CURRENT_STATE.md`.

Proof:

- all fail-closed proof-runner and retention checks pass;
- `proof_eligible: true`;
- host, capability, package, artifact, APT and repository failure sets are empty;
- retained bundle bytes and repository binding verify independently;
- no frozen WP01–WP14 contract is weakened;
- authorization occurs only in the reviewed closure merge.

Exit gate:

- `Runtime implementation: AUTHORIZED`.

# PROGRAMME A — Online Ptah Alpha: exact first vertical slice

Programme A is the smallest coherent world proving Ptah identity. Its ordered work is authoritative from the existing Phase 0C implementation/proof map.

## A01 — Repository, contracts and reproducible scaffold

Maps: P0C-I001; Master Plan sections 9, 12, 16, 22; WP01–WP14.

Deliver:

- accepted monorepo layout;
- Rust workspace and Node/browser package boundaries;
- exact toolchain and dependency locks;
- frozen contract import lock;
- reproducible generated bindings;
- migration and conformance harness wiring;
- licence, notice and source-policy enforcement;
- CI reports tied to exact commit.

Proof:

- clean generation is byte-identical twice;
- modified catalog digest fails;
- network-disabled schema generation passes;
- private and restricted paths are absent from public packaging;
- direct dependencies and immutable action pins are inventoried.

Dependencies: P01.

Exit: scaffold FROZEN and PROVEN; still no runtime behavior claimed until the relevant package exists.

## A02 — Node identity, Generation and host truth

Maps: P0C-I002; WP01, WP02, WP04, WP11.

Deliver:

- stable Node identity;
- Node revision and Generation records;
- boot and process evidence without identity leakage;
- host capability snapshot;
- Node health, readiness, reachability and pressure projections;
- configured capability, compatibility, resource and worker-capacity baselines;
- bounded missing-capability and degradation advisory generation;
- Event and Receipt correlation.

Proof:

- Node identity survives agent restart;
- Generation changes after restart;
- stale-generation commands fail and remain evidenced;
- process ID, hostname and boot ID cannot replace Node identity;
- health and capability claims are evidence-bound;
- a missing capability produces an advisory that identifies evidence, expected condition, impact and uncertainty without inventing a user goal;
- worker-capacity claims are tied to exact Node/Provider evidence;
- advisory creation cannot install or approve an upgrade.

Dependencies: A01.

## A03 — Ledger, schema versions and crash-safe migrations

Maps: P0C-I003; WP01–WP06.

Deliver:

- `ptah-ledger` interfaces;
- SQLite WAL implementation;
- entity/schema version registry;
- immutable numbered directional migrations;
- transactional write and checkpoint policy;
- repository-owned query boundaries.

Proof:

- restart preserves canonical records;
- interrupted transaction cannot manufacture success;
- migration replay is deterministic;
- incompatible migration fails closed;
- backend row IDs never escape as canonical identities.

Dependencies: A01, A02.

## A04 — Activity, Operation, Attempt, Event and Receipt runtime

Maps: P0C-I004; WP02, WP04, WP11, WP12.

Deliver:

- independent lifecycle engines;
- Activity registry and scheduling queue;
- Operation and Attempt creation;
- retry, cancellation and failure propagation;
- Event streaming;
- immutable Receipt generation;
- caller-defined Recipe/Plan worker formation execution;
- primary/verifier and other declared independence projections;
- worker checkpoint, partial-result and conflict evidence;
- repeated-failure correlation and diagnostic Event/Artifact emission;
- resource and timing evidence.

Proof:

- at least ten independent Activities run concurrently;
- one failure does not collapse unrelated Activities;
- cancellation remains scoped;
- retry creates a new Attempt;
- reused Attempt identity fails;
- acknowledgement-only completion fails;
- failed and cancelled work remains queryable;
- a caller-selected two-human-equivalent ten-for-two Recipe creates twenty bounded worker slots;
- each failed retry creates a distinct Attempt and requires submitted Policy authority;
- configured independent-check lanes cannot silently collapse into one worker;
- conflicting worker outputs remain visible rather than being forced into agreement;
- worker completion cannot become result acceptance;
- repeated failures may produce a bounded advisory, but no new job or upgrade begins without a caller submission;
- unrelated Activities remain runnable when their requirements are satisfied.

Dependencies: A02, A03.

## A05 — Native process, PTY and multi-terminal Provider

Maps: P0C-I005; WP02, WP04, WP05, WP09, WP11.

Deliver:

- native process Provider;
- PTY-backed terminal Activities;
- independent stdout/stderr streams;
- input, resize, detach and reconnect;
- terminal attachment and control leases;
- Provider revision and Generation;
- truncation and stream limitation records.

Proof:

- several terminals remain independent;
- client disconnect does not terminate a durable terminal unless Policy requires it;
- stale terminal attachment and stale control lease are fenced;
- stream ordering and truncation limits remain visible;
- process exit is independently verified.

Dependencies: A04.

## A06 — Persistent Workspace, Session and authority projection

Maps: P0C-I006; WP05, WP09, WP11; AI Project Workspace profile.

Deliver:

- persistent Workspace identity;
- Workspace revisions and provider bindings;
- Session attach/detach;
- Workspace-scoped Objects, Activities, terminals and Policies;
- participant and Grant projection;
- restart recovery projection;
- worker formation, role, checkpoint and partial-result recovery projection;
- basic handoff record.

Proof:

- Workspace identity survives disconnect and runtime restart;
- Session changes do not replace Workspace identity;
- missing attachments remain explicit;
- stale Session authority fails;
- cross-Workspace retrieval fails without Grant;
- agent replacement preserves authority and handoff state;
- interrupted worker formations recover without losing role, independence, checkpoint or conflict evidence.

Dependencies: A03, A04, A05.

## A07 — Object, Revision, Artifact, Location and local CAS

Maps: P0C-I007; WP03, WP07, WP10.

Deliver:

- Content hashing;
- Object registration;
- immutable Revision records;
- Relationship and View foundations;
- digest-addressed local CAS;
- Artifact promotion;
- Location and provenance records;
- integrity verifier.

Proof:

- identical bytes may deduplicate without collapsing distinct logical Objects;
- changed bytes create distinct Content identity;
- moved storage preserves Artifact identity;
- digest mismatch blocks registration;
- a generated candidate cannot silently become canonical Artifact;
- producing Activity and exact Receipt remain linked.

Dependencies: A03, A04, A06.

## A08 — Upload and resumable download engine

Maps: P0C-I008; WP03, WP06, WP11.

Deliver:

- upload API and shell path;
- resumable download;
- retained partial state;
- streaming digest;
- destination read-back verification;
- transfer progress Events;
- queue, pause and resume foundations;
- safe destination materialization.

Proof:

- interrupted transfer resumes without restarting;
- corrupted partial data is detected;
- provider acknowledgement cannot claim completion;
- path traversal and destination escape fail;
- exact source and destination digests are retained;
- transfer Activity does not block terminals or unrelated work.

Dependencies: A04, A07.

## A09 — Hardened Git Provider

Maps: P0C-I009; WP02–WP07, WP11.

Deliver:

- clone or mirror as receipted Activity;
- exact remote and commit resolution;
- protocol allow-list;
- credential-reference boundary;
- hook suppression;
- explicit submodule and LFS policy;
- repository Object/Revision projection;
- failed clone evidence.

Proof:

- exact remote and resolved commit are retained;
- disallowed protocols fail closed;
- untrusted hooks do not execute;
- submodule policy cannot be bypassed silently;
- worktree paths remain Locations/Aliases;
- failed and partial clones remain evidenced.

Dependencies: A04, A06, A07, A08.

## A10 — OCI container Provider

Maps: P0C-I010; WP02, WP04, WP07, WP11.

Deliver:

- pinned containerd/runc integration;
- exact image digest binding;
- isolated execution and resource limits;
- Provider capability and Generation;
- process/output/exit evidence;
- backend replacement projection;
- explicit network and mount Policy.

Proof:

- backend IDs remain Aliases;
- mutable tag without digest cannot satisfy exact proof;
- start ACK does not equal workload success;
- stale Provider Generation fails;
- replacement simulation preserves Ptah identities;
- unauthorized mount/network capability fails closed.

Dependencies: A04, A06, A07.

## A11 — Browser Provider

Maps: P0C-I011; WP02–WP05, WP09, WP11.

Deliver:

- Playwright/Chromium service;
- Browser Profile, Process, Context and Page projections;
- navigation and post-condition verification;
- download/upload integration;
- screenshot, console and network evidence foundations;
- detach/reconnect;
- privacy filtering.

Proof:

- persistent profile survives Provider restart where Policy permits;
- stale Context/Page Generation fails;
- navigation ACK does not equal page-state success;
- private browser data does not enter public logs;
- provider IDs remain Aliases;
- Browser work continues after client disconnect when requested.

Dependencies: A04, A06, A07, A08.

## A12 — Archive decomposition Provider

Maps: P0C-I012; WP03, WP08, WP11.

Deliver:

- libarchive-backed read-only decomposition;
- archive inventory;
- child Object and View registration;
- recursive depth and resource Policy;
- encrypted, malformed, partial and unsupported handling;
- coverage and limitation report;
- safe materialization.

Proof:

- source Object remains unchanged;
- skipped and unknown ranges remain explicit;
- traversal entries cannot escape root;
- malformed archive cannot claim complete coverage;
- backend replacement preserves source/decomposition identity;
- decompression bomb limits fail safely.

Dependencies: A07.

## A13 — Checkpoint, restart and verified recovery

Maps: P0C-I013; WP04–WP06, WP11.

Deliver:

- checkpoint request and result;
- integrity and compatibility verification;
- Workspace/process/terminal/browser metadata capture;
- Node agent restart;
- restore run;
- independent Recovery Verification;
- explicit reconciliation of Activities, attachments, Leases and partials.

Proof:

- checkpoint existence does not equal restore success;
- recovery creates new Generations;
- stale Leases and fences do not survive;
- missing evidence yields failed/inconclusive recovery;
- retained Activities and terminal attachments reconcile explicitly;
- uncertain external effects remain visible.

Dependencies: A02–A12 as applicable.

## A14 — Human Alpha control surface

Maps: Master Plan section 6.4; WP05, WP09, WP11.

Deliver:

- minimal Ptah home;
- Workspace selector;
- Activity Centre;
- Object/Artifact explorer;
- multi-terminal panel;
- transfer view;
- Browser panel;
- Provider/Node health view;
- platform diagnostic advisory and missing-capability panel;
- worker formation, role, checkpoint, conflict and partial-result panel;
- caller controls to dismiss, defer, choose an alternative or submit an authorized upgrade Activity;
- checkpoint/reconnect controls;
- evidence and limitation links.

Proof:

- a human completes the vertical slice without an AI caller;
- stale UI projection cannot issue protected control;
- closing/reopening client restores accurate state;
- mobile/tablet projection does not hide critical status or approval controls;
- Ptah presents observed facts separately from upgrade suggestions;
- worker completion is visually separate from caller/reviewer acceptance;
- no advisory can approve or execute its own recommendation.

Dependencies: A05–A13.

## A15 — Exact-head Online Ptah Alpha acceptance

Maps: P0C-I014; WP13, WP14.

Deliver:

- clean exact physical or accepted host revision;
- exact dependencies and backend artifacts;
- complete positive, negative and recovery suite;
- immutable report bundle;
- implementation commit binding;
- limitations record;
- release candidate and rollback instructions.

Proof:

- WP13 structural and semantic conformance passes;
- frozen WP14 first-slice suite passes;
- offline schema resolution passes;
- reports, logs, Receipts and Artifacts are digest-bound and retained;
- green status without reports fails;
- human operator and Hunter handoff tests pass;
- missing capability and degraded Provider advisories pass positive, false-positive, stale-evidence and unresolved-upgrade tests;
- ten-for-two formation tests prove bounded workers, independent evidence, checkpoint recovery, visible conflicts and no automatic result acceptance;
- exact-head proof confirms Ptah cannot choose caller work or autonomously install an upgrade.

Dependencies: A01–A14.

Milestone: **Online Ptah Alpha**.

# PROGRAMME B — Object World Beta

## B01 — Transfer and storage expansion

Deliver:

- resumable upload;
- segmented and multi-source download adapter;
- transfer priority and queue policy;
- Node-to-Node, object-store and Drive export adapters;
- deduplication and retention policy;
- Sync Relationship, Cursor, Conflict and Resolution;
- Backup Policy, Snapshot, Verification, Prune and Restore.

Proof:

- large interrupted uploads/downloads resume;
- synchronization conflict is explicit;
- backup and sync are not conflated;
- restored bytes do not claim Workspace recovery;
- optional remote adapter failure does not block local work.

Dependencies: A15.

## B02 — General type detection and progressive decomposition

Deliver:

- detector evidence aggregation;
- true-type and declared-type comparison;
- progressive Levels 0–3;
- recursion and resource policies;
- child relationship graph;
- searchable metadata.

Proof:

- detector disagreement is preserved;
- unsupported regions remain explicit;
- recursion limits fail safely;
- original Content remains immutable.

Dependencies: A12, B01.

## B03 — Documents and structured text

Deliver:

- document detection;
- metadata/text extraction;
- page/render Views;
- office/PDF/HTML adapters where lawful;
- citation/source anchoring;
- safe preview and conversion.

Proof:

- extraction and rendering limitations are recorded;
- malicious document content remains isolated;
- converted output links to exact source Revision.

Dependencies: B02.

### B03 follow-up — Editable Office document provider qualification

This extends the existing Media and Document Facility, Document Domain Pack and D01/D08 integration; it does not reopen B03 passive extraction or create a parallel office suite. Select a replaceable, versioned editor provider with explicit supported formats and limitations. Admit legacy DOC, DOCX and ODT individually only after real round-trip qualification; do not infer editing support from detection, preview, conversion or application launch. PDF form filling is a separate format-specific qualification.

Deliver:

- open an exact existing Document Object Revision and create a scoped editable session through the owning Provider/Grant/lease contracts;
- support targeted human and caller-directed AI changes to text, tables, fields and forms, preserving unrelated formatting, headers, footers, embedded images and layout;
- preserve original bytes; save edits as a derived Revision with explicit source, provider/version, change evidence and export format; never silently replace a legacy format or original document;
- expose editable-session availability and unsupported capabilities truthfully in D01, with D08 used only for admitted application providers;
- support local processing and approved provider-backed editing; no automatic upload of private documents, macro execution or external resource loading;
- report missing/unverified field values and conversion/layout limitations; no fabricated data or inferred acceptance.

Acceptance: a synthetic three-page business-registration questionnaire modeled on a real external form, including merged tables, labels, blank cells, headers/footers and images. Prove exact source hash, targeted edits, unchanged unrelated structures, independent saved-file readback, page rendering without clipping or unintended page drift, and original preservation. Exercise failure/recovery and rejection of unsupported formats or unsafe active content. Private live documents and their values remain outside Git and public proof artifacts. A real authorized questionnaire can be a separate private workload proof. This is an open qualification, not a declaration of existing runtime support.

## B04 — Images, audio and video

Deliver:

- metadata and technical inspection;
- thumbnails and previews;
- image transformation;
- audio/video probes and frame/waveform Views;
- controlled transcoding;
- large-media partial and cache policy.

Proof:

- transformations produce new Revisions/Artifacts;
- source bytes remain unchanged;
- incomplete media cannot claim full duration/coverage;
- heavy transcode does not block unrelated work.

Dependencies: B02.

## B05 — Executables and application packages

Deliver:

- PE, ELF, Mach-O and library inspection;
- import/export, section and signature Views;
- APK/AAB/DEX decomposition;
- embedded-object relationships;
- package metadata and safe static inspection.

Proof:

- static analysis does not claim execution success;
- packed/unknown regions remain explicit;
- extracted children retain provenance.

Dependencies: B02.

## B06 — Session Vault v1

Deliver:

- archive/export/import;
- Workspace versions;
- verified Session bundle;
- Object and Artifact manifest;
- readable recovery export;
- compatible restore on another Node;
- explicit conflicts and missing capabilities.

Proof:

- Workspace survives control and Node restart;
- compatible Node resume works;
- incompatible target fails with exact missing capability;
- recovered state is independently verified.

Dependencies: A13, B01–B05.

## B07 — Search v1

Deliver:

- filename and metadata search;
- document text and source symbol adapters;
- logs, Activities and Artifact search;
- index revision and rebuild;
- source-bound results.

Proof:

- index deletion/rebuild does not change canonical Objects;
- result points to exact source and Revision;
- private Workspace content remains isolated.

Dependencies: B02–B06.

Milestone: **Object World Beta**.

# PROGRAMME C — Firmware and Device Beta

## C01 — Disk image and partition foundations

Deliver:

- MBR/GPT parsing;
- raw/sparse conversion;
- partition Objects and Views;
- block-range coverage;
- safe read-only mount/materialization;
- comparison foundations.

Proof:

- partition boundaries and unknown ranges are exact;
- corrupt maps remain partial/inconclusive;
- source image remains immutable.

Dependencies: B02, B05.

## C02 — Filesystem Providers

Deliver in evidence-driven order:

- ext4;
- EROFS;
- F2FS;
- SquashFS;
- UBI/UBIFS;
- FAT;
- NTFS;
- ISO;
- later APFS/HFS through compatible Nodes.

Proof:

- read coverage and limitations are explicit;
- mount/provider IDs remain Aliases;
- traversal and unsafe materialization fail;
- unsupported features do not claim completeness.

Dependencies: C01.

## C03 — Generic Android image and OTA pack

Deliver:

- boot, vendor boot, init boot, DTBO and vbmeta inspection;
- dynamic partitions and `super.img`;
- Android OTA and `payload.bin`;
- partition and manifest relationships;
- comparison and rebuild proof levels.

Dependencies: C01, C02.

## C04 — Apple IPSW/OTA/IMG4 pack

Deliver read-first inventory, component extraction, signing/manifest Views and explicit supported proof levels.

Dependencies: C01, C02.

## C05 — MediaTek pack

Deliver scatter/bundle inventory, partition relationships and integration with lawful MTK/META evidence. Physical writes remain outside static pack authority.

Dependencies: C01, C02.

## C06 — Unisoc and Qualcomm packs

Deliver PAC/FDL and MBN/ELF/Firehose/XML static families with explicit loader/programmer evidence boundaries.

Dependencies: C01, C02.

## C07 — Reserved vendor completion packs

Samsung, Huawei/Honor, LG, Sony, OPPO/Realme/OnePlus, embedded and unknown-vendor lanes are added only with lawful samples, source and proof.

Dependencies: C01–C06.

## C08 — Device identity and transport substrate

Deliver:

- stable Device identity and candidate grouping;
- interface and connection epochs;
- ADB, Fastboot/Fastbootd, Apple and supported USB/serial observation Providers;
- Device Lease and Fence;
- protocol Operation/Attempt evidence;
- unstable USB recovery.

Proof:

- backend serial/port IDs remain Aliases;
- multiple-device ambiguity fails closed;
- stale epoch/Provider Generation fails;
- read evidence and write authority remain separate.

Dependencies: A04, A06, A07, A13.

## C09 — TTG Device X-Ray workload admission

Deliver read-only evidence workflow, exact repository pin, private/public boundary, profiles and fixtures.

Proof:

- observations correlate without manufacturing authority;
- disagreement and stale evidence remain visible;
- no destructive action is exposed.

Dependencies: C01–C08.

## C10 — Android Application and Device Session v1

Deliver:

- emulator and physical-device session;
- package install/version/signature verification;
- application launch/stop;
- UI hierarchy and semantic target;
- touch/type/scroll/keyboard/clipboard;
- screenshots, recording and logs;
- recovery and cleanup.

Proof:

- stale UI target is reacquired;
- input acknowledgement requires post-condition read-back;
- Device Session authority is leased and fenced;
- cleanup is independently verified.

Dependencies: C08, B05.

## C11 — Device Manager and MIBU workload admissions

Admit reversible DPC policy first, then cross-application/device workflow. Restricted recovery remains a separate later adapter family.

Dependencies: C09, C10.

Milestone: **Firmware and Device Beta**.

# PROGRAMME D — Full Workspace Release

## D01 — Human Workspace shell v2

Deliver mature docking/layout, editor integration, object/browser/application/device/media panels, responsive layouts, control transfer, approvals and accessibility.

Dependencies: A14, B, C.

## D02 — AI Project Workspace substrate and application adapters

Deliver:

- `ptah.workspace.ai_project.v1` neutral manifest;
- exact Workspace, Session, Activity, Object and Artifact retrieval APIs;
- caller-metadata round-trip without Ptah interpretation;
- parallel Session/thread projections;
- reusable Artifact Library;
- model-independent stored state and handoff Artifacts;
- exact caller-submitted scheduled Activity inputs;
- Hunter adapter for Hunter-owned context selection and coordination;
- Sergeant adapter for independent review execution and retained Sergeant results.

Proof:

- no cross-Workspace leakage under configured Grants;
- conflicting caller authority labels remain stored with no Ptah-selected winner;
- model replacement preserves stored state, provenance and configured access;
- scheduled Activity sees only caller-specified, mechanically granted inputs;
- private Hunter records cannot be read from a public Workspace without configured release and Grant;
- Sergeant findings remain Sergeant Artifacts and never become a Ptah verdict;
- Ptah Core performs no context selection, approval, review, promotion or next-action choice.

Dependencies: B06, B07, D01, WP10/11 implementation.

## D03 — Knowledge, Data and Search v2

Deliver document indexing, source symbols, firmware manifests, partition data, structured datasets, tables, query/citation evidence and database Domain Pack.

Dependencies: B07, C.

## D04 — Recipes and service registry

Deliver deterministic Recipes, versioned proposals/acceptance, service/exposed-port registry, reusable execution plans and parameter/secret boundaries.

Dependencies: A04, A10, B, D03.

## D05 — Package and Plugin lifecycle

Deliver discovery, install, exact pin, activation, health, rollback and removal with public/private and licence controls.

Dependencies: D04, WP10/11 implementation.

## D06 — Provenance, SBOM, signing and proof bundles

Deliver in-toto/Witness-compatible provenance, SBOM, Cosign-compatible signatures, ORAS relationships, trust policy and independent verification.

Dependencies: A07, A09, A10, D04.

## D07 — Security evidence and reproduction

Deliver authorization/plan/target records, Observation and Finding flows, remediation verification, Reproduction Runs, Evidence Cards and optional security workload adapters.

Dependencies: D06, WP12 implementation.

## D08 — Application platform expansion

Deliver Linux native/packaged applications, Windows Node/VM, macOS Node, compatible iOS Simulator and remote application display in an evidence-driven order.

Dependencies: D01, C10, Programme E foundations where remote Nodes are needed.

## D09 — Full Workspace release acceptance

Proof concurrent human and agent operation, long-running recovery, provider replacement, provenance, security evidence, plugin rollback and complete public/private audit.

Milestone: **Full Workspace Release**.

# PROGRAMME E — Distributed Ptah

## E01 — Secure multi-Node identity and connection

Deliver Node enrollment, revision/Generation, secure channel, capability announcements and reconnect.

Dependencies: A15, D06.

## E02 — Placement, Reservation, Lease and Fence runtime

Deliver Policy-aware placement, resource reservation, dispatch eligibility, expiry and stale-owner fencing.

Dependencies: E01, WP11 implementation.

## E03 — Node-to-Node Object and Artifact transfer

Deliver direct and relay transfer, resumable movement, cache policy and exact integrity verification.

Dependencies: E01, B01.

## E04 — Compatible Workspace movement

Deliver capability comparison, checkpoint bundle movement, target restore and Recovery Verification.

Dependencies: E02, E03, B06.

## E05 — Platform Nodes

Admit in order based on proof need:

- always-on Linux mini PC;
- workstation/GPU Node;
- Windows Node;
- macOS Node;
- Android/Device Nodes.

## E06 — Intermittent and local-first operation (source DONE; reliability proofs non-blocking)

Deliver offline queues, local authority boundaries, sync/reconciliation and useful degraded operation.

Dependencies: E01–E05.

## E07 — Distributed acceptance

Proof one Workspace safely uses several machines while preserving Activity ownership, Object identity, authority and recoverability.

Milestone: **Distributed Ptah**.

# PROGRAMME F — OS-ready foundation

Private integration lane; public Ptah remains OS-neutral.

## F01 — Declarative service and package profile

Package proven Ptah services, Providers and dependencies without changing contracts.

## F02 — Hardware and Device rules

Define hardware profiles, udev/Device rules, diagnostics and capability evidence.

## F03 — Virtualization and local workload substrate

Integrate QEMU/KVM/libvirt and optional stronger isolation Providers from proven interfaces.

## F04 — Bootable image and installation

Build reproducible installation/image process, offline package cache and recovery media.

## F05 — Update, rollback and encryption

Deliver atomic or otherwise verified updates, compatible rollback, disk encryption and recovery.

## F06 — Desktop and local shell integration

Integrate the Human Workspace shell with the selected desktop/compositor without making the desktop Ptah’s public identity.

## F07 — OS-ready acceptance

Prove the environment packages released Ptah services and can update/rollback without redesigning canonical identity or data.

Milestone: **OS-ready foundation**.

# 5. Cross-programme tracks

## Track X1 — Conformance and migrations

Runs in every package:

- local schema resolution;
- generated binding verification;
- migration and compatibility fixtures;
- backend replacement;
- exact-head structural and semantic reports.

## Track X2 — Security and privacy

Runs in every package:

- threat and misuse boundary;
- secrets and private-data scan;
- least privilege;
- audience/redaction/retention;
- dependency and supply-chain review;
- protected-action approval and read-back.

## Track X3 — Observability and evidence

Runs in every package:

- Event and trace correlation;
- exact Activity/Operation/Attempt identity;
- resource and timing evidence;
- immutable Receipt/Artifact retention;
- limitations and negative evidence;
- diagnostic advisory evidence, expected conditions, uncertainty and post-upgrade recheck state;
- worker formation role, independence, checkpoint, retry, conflict and partial-result evidence.

## Track X4 — Human usability

Runs from Alpha onward:

- direct human control;
- accessible status and failure state;
- desktop/tablet/mobile projection where appropriate;
- no critical function hidden behind AI-only interaction.

## Track X5 — Recovery and handoff

Runs in every substantial Session:

- exact branch/commit;
- completed work;
- active blockers;
- failed attempts;
- evidence links;
- next safe action;
- durable `AI_HANDOFF.md` and current-state update.

# 6. Release and promotion rules

A release candidate may be promoted only when:

- all included packages are PROVEN;
- exact source/dependency/provider identities are retained;
- public/private and licence review passes;
- rollback and recovery instructions exist;
- known limitations are published at the appropriate audience;
- negative and partial results are not erased;
- the release is independently reviewable from retained evidence.

Security or dependency changes that affect runtime identity create new Provider/host revisions and rerun the relevant proof suites.

# 7. Current programme state

P00 Master-plan authority closure: COMPLETE.

P01 Physical-host and ADR-0033 closure: ACTIVE and BLOCKED on access to the actual pinned host.

Programme A runtime packages: PLANNED and NOT AUTHORIZED.

Programmes B–F: PLANNED, dependency-ordered, and not active.

Runtime implementation: **NOT AUTHORIZED**.

# 8. Accepted Phase 0C-19 amendments to the delivery load

<!-- PHASE-0C-19-DEEP-WORKSPACE-ROADMAP-RECONCILIATION -->

Status: accepted supplement under ADR-0037; roadmap version `1.1.0` is operative.

The following requirements are added to the named packages. They are not optional later enhancements; after acceptance they are part of each package's definition of done.

## A01 amendment

Lock the `ptah.workspace.operations.v2` profile, gap map and fixtures; validate all effect, availability, result, schedule and timing vocabularies; prove zero new Core family and zero frozen-contract reopening.

## A02 amendment

Expose exact capability and limit evidence used by operation discovery and scheduling. Resource shortage or unavailable capability is reported without silently shrinking caller scope.

## A04 amendment

Deliver typed/lazy operation discovery, effect-class projection, schedule kind and timing mode, explicit progress/partial state, distinct result states, approval/Grant/Provider-access Receipts, exact preconditions and expected/observed conflict evidence.

## A06 amendment

Deliver cross-device and cross-interface continuation, exact Provider/account binding provenance, scheduled input manifests, model-independent handoff records and stable resource-handle retention.

## A07 amendment

Deliver explicit `external_reference`, `indexed_reference`, `mounted_read_only`, `materialized_copy` and `generated_artifact` projections; retain source freshness/provenance; model stable large-result identity and incremental access metadata.

## A08 amendment

Deliver the explicit reference-to-materialization Activity path, materialization Receipts, retention/deletion policy, and incremental delivery for large transfer results without conflating remote references with local bytes.

## A09 amendment

Require exact inspected branch-head or Revision preconditions for protected mutations. Draft/patch creation is not merge; moved targets fail closed with expected and observed identities.

## A11 amendment

Require exact Browser Context/Page freshness, separate download references from local materialization, preserve external account permission separately from configured confirmation and verify navigation/post-condition truth.

## A13 amendment

Recover stable result handles, partial Artifacts, schedule inputs and conflict Receipts. Retry creates a new Attempt; uncertain external effects and moved-target conflicts remain visible.

## A14 amendment

Expose typed operations and effect classes; separate external access, Grant and approval; show reference/materialization state, exact/flexible/condition schedules, honest result states, partial completion, stable paged/searchable results, precondition conflicts and explicit limits. View style never creates authority.

## A15 amendment

Run the deep-study positive and adversarial corpus: 22 capabilities, 20 fixtures and the profile's 26 original cases, plus proof that Ptah cannot gain semantic context, review, approval, acceptance or next-action authority.

## Programme B amendments

- **B01:** permission-aware remote references, explicit materialization, retained partials, stable result handles and visible transfer/provider limits.
- **B06:** cross-Node/interface continuity with stable handles, exact scheduled inputs, conflict state and missing-capability evidence.
- **B07:** permission-aware retrieval, freshness/sync checkpoints, incremental results and exact index-versus-canonical-source distinction.

## Programme D amendments

- **D01:** mature operation discovery, typed Views, approvals, scheduling, partial results, stable handles, conflicts, limits and accessibility.
- **D02:** implement both `ptah.workspace.ai_project.v1` and compatible `ptah.workspace.operations.v2`; Hunter and Sergeant remain caller adapters.
- **D03:** indexed references, exact citations, source freshness, incremental result access and canonical-source separation.
- **D04:** versioned operation descriptors, effect metadata, staged observe/draft/simulate/execute/verify Recipes, schedules and preconditions.
- **D09:** prove the complete deep-study corpus under human, Hunter and Sergeant use without Ptah authority drift.

## Programme E amendments

- **E04:** preserve stable result handles, availability/materialization state, scheduled inputs and exact preconditions during Workspace movement.
- **E06:** expose stale freshness, unavailable Providers, queued schedules, partial state and limits honestly during intermittent/offline operation.
- **E07:** prove permission, result-state, conflict, scheduling and continuity semantics across multiple Nodes.

## Cross-programme track amendments

- **X1:** conformance for operation descriptors, effect classes, availability states, schedule/timing modes, result states and precondition compatibility.
- **X2:** Provider/account provenance, least privilege, approval separation, no silent materialization and no implicit global access.
- **X3:** progress, partial outputs, stable handles, limits, conflicts, expected/observed revisions and distinct result states.
- **X4:** consistent presentation of effects, approval boundaries, materialization truth, limits and partial completion on desktop/tablet/mobile.
- **X5:** recovery of handles, source/target identities, interrupted schedules, partial Artifacts and model-independent handoffs.

## P01 sequencing amendment

P01 resumes after ADR-0037 acceptance. The `Ptah-space` main head remains `23dc4b19a0189ba55e08dfa124761efa806bd68b` and is confirmed as the exact non-runtime physical-proof candidate. Physical-host collection has not started.

```text
Phase 0C-19: COMPLETE
ADR-0037: ACCEPTED
P01: ACTIVE / BLOCKED ON EXACT PHYSICAL HOST
physical-host collection: NOT STARTED
ADR-0033: PROPOSED
Runtime implementation: NOT AUTHORIZED
```
