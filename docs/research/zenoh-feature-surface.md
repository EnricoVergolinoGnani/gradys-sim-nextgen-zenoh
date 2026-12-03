# Zenoh feature surface and semantics

Research for issue #2 ("Zenoh feature surface and semantics"). It feeds the feature-scope decision and does **not** make that decision.

**Question.** What does Zenoh specify for each user-facing feature (pub/sub `put`/`delete`/`subscribe`, queries `get` + queryables, storages, liveliness tokens, QoS: reliability, priority, congestion control, express)? Which of these features mean anything inside GrADyS-SIM NextGen's event-driven, range-limited, lossy radio medium?

**Sources (primary, checked 2026-12-02).**

- **[SPEC]** Zenoh Protocol Specification 1.0.0 (protocol version 0x09): https://spec.zenoh.io/spec/1.0.0/index.html
- **[RS]** Rust API reference, `zenoh` 1.10.2: https://docs.rs/zenoh/latest/zenoh/ and `zenoh-ext` 1.10.2: https://docs.rs/zenoh-ext/latest/zenoh_ext/
- **[MAN]** zenoh.io manual: https://zenoh.io/docs/manual/abstractions/ and https://zenoh.io/docs/manual/plugin-storage-manager/
- **[CFG]** `DEFAULT_CONFIG.json5` on eclipse-zenoh/zenoh `main`: https://github.com/eclipse-zenoh/zenoh/blob/main/DEFAULT_CONFIG.json5
- **[BLOG]** First-party Zenoh blog posts, cited where the spec and the API docs are silent. They are older than the current release, so they may no longer match it.

**Simulator facts used in the relevance notes.** Taken from `gradysim/simulator/handler/communication.py` and `gradysim/protocol/messages/communication.py`:

- A node can issue only `SEND(destination, str)` or `BROADCAST(str)`.
- Each delivery is checked once, at send time, against `transmission_range` (a sphere) and `failure_rate` (an independent Bernoulli drop). It is then scheduled `delay` seconds later.
- The medium has no queue, no bandwidth model, no acknowledgements and no feedback to the sender. With a constant `delay`, messages arrive in send order.
- A per-command `CommunicationMedium` override exists (`handle_command(..., medium=...)`).
- A BROADCAST reaches only in-range nodes. There is no multi-hop forwarding, so any relaying would have to be done by the protocol.

---

## 1. Key expressions and selectors (foundation for everything else)

**What Zenoh specifies**

- "A key expression denotes a set of keys." Chunks are separated by `/`. `*` matches within one chunk, `**` matches zero or more chunks and `$*` matches part of a chunk. Every key expression has a canonical form. [MAN abstractions; SPEC concepts/key-expressions]
- A selector is a key expression, optionally followed by `?` and `;`-separated `k=v` parameters. "The key expression ... is the part of the selector that routers will consider when routing." [MAN]
- Messages are matched by **intersection**: a PUSH reaches every subscriber "whose declared key expression intersects the target key expression", and a query reaches the queryables whose key expression intersects it. [SPEC data-plane/push, data-plane/query]

**Simulation relevance.** High, and it does not depend on the medium. Every other feature routes by key-expression intersection, so the plugin needs a matcher whatever scope is chosen. This is pure string logic.

## 2. Pub/sub: `put`, `delete`, subscribers, publishers

**What Zenoh specifies**

- **PUSH:** "A Push delivers an unsolicited data publication to all subscribers whose declared key expression intersects the target key expression." It carries one of two bodies [SPEC data-plane/push]:
  - **PUT:** "Delivers a new or updated value to a key expression."
  - **DEL:** "Signals that the resource at a key expression has been deleted". It "carries no data payload; only an optional timestamp and metadata extensions."
- **Optional fields** on PUT and DEL [SPEC push]:
  - an HLC timestamp. Publishers "SHOULD attach a Timestamp" so that storages can resolve conflicts.
  - an encoding (PUT only)
  - an attachment of user bytes
  - SourceInfo (source ZenohID, entity ID and sequence number), used to "correlate samples from the same publisher" and detect duplicates
- **API:** `Session::put` publishes a `SampleKind::Put` sample and `Session::delete` publishes a `SampleKind::Delete` sample. Subscribers receive both kinds. [RS Session, Publisher]
- **Declared publisher:** a `Publisher` is optional and carries preset QoS. It also offers `matching_status()` / `matching_listener()`, which report whether "there exist Subscribers matching the Publisher's key expression". [RS Publisher]
- **Locality:** `Locality` (`SessionLocal` / `Remote` / `Any`) can restrict delivery to the local session, to remote sessions, or allow both. [RS Locality]
- **Subscriber declaration:** declaring a subscriber sends `D_SUBSCRIBER` through the network "so that intermediate nodes can build forwarding tables". In peer mode, declarations go to "directly connected neighbours". [SPEC session/declarations, architecture/routing]
- **Timestamping:** the first router assigns timestamps (HLC time plus the router's UUID), which makes every value unique and totally ordered without consensus [MAN]. Config default: `timestamping.enabled: { router: true, peer: false, client: false }` [CFG].

**Simulation relevance.** High. This feature maps most directly onto the medium:

- **put:** maps onto BROADCAST, or onto SEND to the known subscribers. Subscribers are notified once per received message.
- **delete:** the same mechanism with a different sample kind.
- **Discovery:** Zenoh's declaration and forwarding-table machinery is what would decide BROADCAST versus SEND. Whether the plugin emulates it (gossiped subscriber declarations) or simply floods is a design choice.
- **Timestamps:** the simulator clock gives a global time, so HLC timestamps can be approximated cheaply. Only storages (section 4) and query consolidation (section 3) use them.
- **Matching status:** only meaningful if the plugin tracks remote subscriber declarations.

## 3. Queries: `get`, queryables, replies

**What Zenoh specifies**

- **Query:** "A Query requests data from all Queryables whose declared key expression intersects the query key expression." The parameters string has "application-defined semantics". [SPEC data-plane/query]
- **Target** (`QueryTarget`) [SPEC query; RS QueryTarget]:
  - `BestMatching` (default): the queryable or queryables that can serve the query most quickly and completely
  - `All`: every matching queryable
  - `AllComplete`: only queryables declared as *complete*
- **Consolidation** (`ConsolidationMode`) [SPEC query; RS ConsolidationMode]:
  - `Auto` (default)
  - `None`: duplicates are possible
  - `Monotonic`: forward a reply unless one with a newer-or-equal timestamp has already been sent for that key
  - `Latest`: hold replies and send only the newest per key

  Monotonic and Latest need timestamps.
- **Completion:** the querier receives zero or more RESPONSE messages, "followed by exactly one RESPONSE_FINAL from each independent source". The query is complete when one of these happens [SPEC query, reply]:
  - a RESPONSE_FINAL has arrived from each source
  - the timeout expires
  - the reply budget is used up
- **Reply bodies:** REPLY wraps a PUT or DEL, and ERR is the failure path. [SPEC reply]
- **Timeout:** "After this duration the querier stops waiting for additional replies". If the request carries no timeout, the querier MAY impose its own [SPEC query]. Config default: `queries_default_timeout: 10000` ms [CFG].
- **Budget:** an optional upper bound on the number of replies. Routers "SHOULD" stop forwarding once it is reached. [SPEC query]
- **Queryable info:** a queryable declaration carries [SPEC declarations]:
  - `complete`: "the queryable guarantees it can answer" every query on its key expression
  - `distance`: hop count from the querier's session
- **API extras:** `accept_replies` (whether replies on disjoint key expressions are accepted), an attachment, and per-query `congestion_control` / `priority` / `express`. [RS SessionGetBuilder]

**Simulation relevance.** High for basic request/reply, which maps to a SEND or BROADCAST request followed by SEND replies.

- **Timeout:** on a lossy medium with no acknowledgements, the timeout is the only completion rule that is guaranteed to fire. A lost RESPONSE_FINAL can never be detected, so timeouts map naturally onto simulator timers.
- **Target:** `All` maps naturally onto a broadcast. `BestMatching` needs a notion of "best" (Zenoh uses distance/completeness), which the plugin would have to define. In range-limited 1-hop terms this could be the closest node or the first replier.
- **Consolidation:** Latest and Monotonic are well defined if replies carry timestamps.
- **Budget:** trivially implementable at the querier.

## 4. Storages

**What Zenoh specifies**

- **Storages and volumes:** "A Storage is a Queryable that also persists published data" [SPEC concepts/entities]. A storage is provided by the `storage_manager` plugin of `zenohd` and is configured with a `key_expr`, an optional `strip_prefix` and a `volume` (backend). The `memory` volume "stores key-value pairs in RAM". [MAN plugin-storage-manager]
- **Timestamps:** the storage manager requires timestamped messages ("enable message timestamping which is required by storage manager"). [storage-manager README, https://github.com/eclipse-zenoh/zenoh/tree/main/plugins/zenoh-plugin-storage-manager]
- **complete:** "A complete storage advertises itself as containing all the known keys matching the configured key expression." Defaults to `false`. It ties into `QueryTarget::AllComplete`. [CFG, commented storage_manager example]
- **Tombstones and garbage collection:** the storage keeps metadata ("wild card updates and deletions (tombstones)"). Old metadata is garbage-collected with `period` (default 30 s) and `lifespan` (default 86400 s). [CFG]
- **Replication:** "If multiple storages subscribing to the same key_expr should be synchronized, declare them as replicas". Replicated samples must be timestamped. [CFG]
- **Alignment protocol:** first-party blog, 2022, written about the then-experimental feature:
  - it exists because "due to packet loss or network partition, an update might not reach a given storage"
  - it is anti-entropy: periodic digest (hash-tree fingerprint) publication, top-down comparison, then queries for the missing data
  - the goal is that replicas hold "the same latest value for each resource"

  [BLOG https://zenoh.io/blog/2022-11-29-zenoh-alignment/]
- **Conflict resolution:** none of the primary sources reviewed spell out a "latest timestamp wins" rule in normative text. It is implied by the timestamping requirement, by the consolidation modes and by the alignment goal.
- **Not in the core spec:** storages are a router plugin. The wire spec only knows queryables and subscribers.

**Simulation relevance.** Medium to high, but it is a composite. A storage is a subscriber plus a queryable plus a timestamped key/value map, and the plugin could build it from sections 2 and 3.

- Range limits and loss mean that replicas on different UAVs *will* diverge. This is exactly the problem Zenoh's anti-entropy alignment addresses, so replication/alignment has real meaning in this setting, unlike in a fully connected LAN.
- Persistent backends (RocksDB, S3, InfluxDB) have no meaning in the simulator.
- Garbage collection of tombstones only matters for long simulations.

## 5. Liveliness tokens

**What Zenoh specifies**

- **Purpose:** liveliness lets a node "signal that it is available on the network". A `LivelinessToken` "is a token whose liveliness is tied to the Zenoh Session and can be monitored by remote applications." [RS liveliness, Liveliness]
- **Operations** [RS Liveliness]:
  - `declare_token(keyexpr)` declares a token
  - `liveliness().declare_subscriber(keyexpr)` gets a `Put` sample when a token appears and a `Delete` sample when one disappears. `history(true)` also replays tokens that already exist.
  - `liveliness().get(keyexpr)` lists the live tokens
- **Wire messages:** `D_TOKEN` "announces the existence of a named liveliness token", and `U_TOKEN` "retracts a previously declared token". Interests with the T bit let a node ask for the current snapshot or for future token declarations. [SPEC declarations, interests]
- **Disappearance on failure** (normative). On session close or **lease expiry**, the node MUST emit `U_SUBSCRIBER`, `U_QUERYABLE` and `U_TOKEN` for the entities declared by the dead session [SPEC session/close, transport/keep-alive]:
  - a lease expires if "a node receives no message from its peer within the effective lease period"
  - each side MUST send something at least every `lease/4`

  So token loss is driven by keep-alive and lease, not by an explicit undeclare.

**Simulation relevance.** High, and arguably the most UAV-relevant feature. A token disappears when its holder's session lease times out, which in the simulator means a UAV flying out of range or a lossy link starving the keep-alives. Emulating it requires:

- periodic keep-alive or heartbeat messages (timers plus BROADCAST)
- a lease timeout per neighbour
- emitting Delete on expiry

The lease and keep-alive period become tunable parameters, and false "disappeared" events under a high `failure_rate` are a real, meaningful effect.

## 6. QoS

### 6a. Reliability

**What Zenoh specifies**

- `Reliability::Reliable` ("Messages are guaranteed to be delivered", the default) and `BestEffort` ("Messages may be lost"). In the Rust API the enum is gated behind the `unstable` feature. [RS Reliability]
- In the protocol, "Reliability is negotiated at the channel level (FRAME/FRAGMENT R flag), not per message". Reliable means "Messages are delivered in order without loss. The transport layer handles acknowledgement and retransmission"; BestEffort means "may be dropped or arrive out of order". [SPEC concepts/qos]
- **Scope is per-hop transport.** The 1.0.0 spec QoS page does not state it explicitly. The first-party reliability post says: "With the default hop to hop reliability strategy data samples can be lost during topology changes". It describes end-to-end and first-router-to-last-router strategies as alternatives [BLOG https://zenoh.io/blog/2021-06-14-zenoh-reliability/].
- **Application-level recovery:** today it lives in `zenoh-ext` `AdvancedPublisher` / `AdvancedSubscriber` [RS zenoh-ext AdvancedSubscriberBuilder]:
  - a publisher cache
  - `sample_miss_detection`
  - `recovery` ("Ask for retransmission of detected lost Samples")
  - `history`

**Simulation relevance.** Meaningful but non-trivial. The medium is natively best-effort (Bernoulli loss plus range cut-off), so BestEffort is free. Reliable has to be *built*: per-hop sequence numbers, ACK/NACK and retransmission over SEND. Even then, a node out of range cannot be reached, which matches Zenoh's own caveat that hop-to-hop reliability loses data across topology changes. The AdvancedSubscriber model (miss detection plus recovery queries) is an alternative that reuses sections 2 and 3. Ordering is already preserved by the constant-delay medium.

### 6b. Priority

**What Zenoh specifies**

- **Levels:** the API has 7 levels: `RealTime` = 1, `InteractiveHigh`, `InteractiveLow`, `DataHigh`, `Data` = 5 (default), `DataLow`, `Background` = 7 [RS Priority]. The wire protocol has 8 queues, adding 0 = Control for protocol messages [SPEC qos].
- **Queues:** with QoS enabled, Zenoh keeps one transmission queue per priority, "serviced in priority order" [RS Priority]. "Higher-priority messages are scheduled before lower-priority messages when the link is congested." Each priority has its own sequence-number space [SPEC qos].
- **Config:** QoS is on by default for unicast and off for multicast. "If qos is false, then only the DATA priority will be allocated." [CFG]

**Simulation relevance.** Low under the current medium. Priority only changes behaviour when there is a send queue and congestion, and `CommunicationHandler` has neither: every message is scheduled at once with the same `delay`. Priority could be carried as metadata, but it would not change any outcome unless the plugin or medium adds a queue, a bandwidth limit, or per-priority delay or loss (a per-command `CommunicationMedium` override is possible).

### 6c. Congestion control

**What Zenoh specifies**

- **Modes** [RS CongestionControl; SPEC qos]:
  - `Drop` (default): "When transmitting a message in a node with a full queue, the node may drop the message."
  - `Block`: "the node will wait for queue to progress"
  - `BlockFirst` (unstable): only the first message in a burst blocks, and the rest are dropped
- **Timing knobs** [CFG]:
  - `wait_before_drop`: 1000 µs before a droppable message is dropped
  - `wait_before_close`: 5 s for blocked messages

**Simulation relevance.** Low under the current medium, for the same reason as priority: there are no queues and no capacity limit, so "full queue" never happens. In the discrete-event simulator, Block would mean deferring the protocol's send, which has no natural trigger.

### 6d. Express

**What Zenoh specifies**

- Express "bypasses the batching layer and is transmitted immediately in its own FRAME". It "should be used sparingly". [SPEC qos]
- "messages are sent without batching. This usually lowers latency but reduces throughput." It is available on publishers and on `get`. [RS PublisherBuilder, SessionGetBuilder]

**Simulation relevance.** None under the current medium. The simulator does no batching: each protocol command is one message. Express would only matter if the plugin batched several Zenoh messages into one simulator string.

---

## Summary table

| Feature | Core spec / API / plugin | Key semantics | Needs | Relevance in GrADyS-SIM medium |
|---|---|---|---|---|
| Key expressions | spec + API | set-of-keys, intersection matching, `*` `**` `$*` | string matcher | Required by everything |
| put / delete / subscribe | spec + API | PUSH(PUT\|DEL) to intersecting subscribers; optional HLC ts, SourceInfo | declaration propagation or flooding | High; direct mapping to BROADCAST/SEND |
| get / queryable | spec + API | target (BestMatching/All/AllComplete), consolidation (Auto/None/Monotonic/Latest), RESPONSE_FINAL per source, timeout (default 10 s), budget | request IDs, timers | High; timeout is the only completion rule guaranteed to fire under loss |
| Storage | plugin (zenohd) | subscriber + queryable + timestamped KV; `complete`; tombstones/GC; replication via anti-entropy digests | timestamps | Medium–high; divergence from loss/range is exactly what alignment targets; backends irrelevant |
| Liveliness token | spec + API | D_TOKEN/U_TOKEN; Put on appear, Delete on disappear; U_TOKEN emitted on lease expiry; history | keep-alive + lease timers | High; out-of-range ⇒ lease expiry ⇒ Delete |
| Reliability | spec (channel flag) + API (unstable) | Reliable = in-order, no loss, per-hop ACK/retx; BestEffort may drop; hop-to-hop loses data on topology change | ACK/retx or miss-detection + recovery | Medium; BestEffort is native, Reliable must be built and is bounded by range |
| Priority | spec + API | 7 API levels (+Control on wire), per-priority queues served in order under congestion | send queues | Low unless queues/bandwidth are modelled |
| Congestion control | spec + API | Drop (default) / Block / BlockFirst on full queue | send queues | Low unless queues are modelled |
| Express | spec + API | skip batching, send immediately | batching | None unless the plugin batches |

## Gaps and open points

- **Reliability scope:** the 1.0.0 spec QoS page does not state hop-by-hop versus end-to-end in normative text. That claim rests on the 2021 first-party blog post and on the transport-layer wording.
- **Storage conflict resolution:** "latest timestamp wins" is implied but not stated normatively in the sources reviewed. The replication config keys have changed across releases (the 2022 blog used `replica_config`; current `DEFAULT_CONFIG.json5` uses `replication` with GC `period`/`lifespan`).
- **BestMatching:** the selection algorithm ("quickly and completely") is implementation-defined. The spec says only that it routes to "the single best-matching queryable".
- **Lease value:** the spec does not give a default lease. The effective lease is the minimum of the values the two sides propose.
- **Matching listener and AdvancedPub/Sub:** these are API-level conveniences (zenoh / zenoh-ext), not wire features. Whether they are in scope is a scope-decision question.
