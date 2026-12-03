# Zenoh routing model: peers, clients, routers and interest propagation

Research for issue #4. Question: how does Zenoh get a publication to a matching
subscriber, and which of those mechanisms could be emulated over GrADyS-SIM's
range-limited, point-to-point/broadcast string medium (multi-hop, partitionable,
mobile nodes)?

This note surfaces facts only. It does not pick a design.

Researched 2026-12-02. Zenoh versions referenced: 1.0.0 (Oct 2024), 1.7.2
(Jan 2026, last release with the old peer routing modes), 1.9.0 / 1.10.2
(Apr / Oct 2026, current, after the "Regions" rewrite).

## Sources

Primary sources used (cited inline as **[Sn]**):

- **[S1]** zenoh.io, *Deployment* guide: https://zenoh.io/docs/getting-started/deployment/
- **[S2]** `DEFAULT_CONFIG.json5` at tags
  [1.0.0](https://github.com/eclipse-zenoh/zenoh/blob/1.0.0/DEFAULT_CONFIG.json5),
  [1.7.2](https://github.com/eclipse-zenoh/zenoh/blob/1.7.2/DEFAULT_CONFIG.json5),
  [1.10.2](https://github.com/eclipse-zenoh/zenoh/blob/1.10.2/DEFAULT_CONFIG.json5)
- **[S3]** Zenoh routing source code at tag 1.7.2, `zenoh/src/net/`:
  [`routing/hat/p2p_peer/`](https://github.com/eclipse-zenoh/zenoh/tree/1.7.2/zenoh/src/net/routing/hat/p2p_peer),
  [`routing/hat/linkstate_peer/`](https://github.com/eclipse-zenoh/zenoh/tree/1.7.2/zenoh/src/net/routing/hat/linkstate_peer),
  [`routing/hat/router/`](https://github.com/eclipse-zenoh/zenoh/tree/1.7.2/zenoh/src/net/routing/hat/router),
  [`routing/hat/client/`](https://github.com/eclipse-zenoh/zenoh/tree/1.7.2/zenoh/src/net/routing/hat/client),
  [`protocol/network.rs`](https://github.com/eclipse-zenoh/zenoh/blob/1.7.2/zenoh/src/net/protocol/network.rs),
  [`protocol/linkstate.rs`](https://github.com/eclipse-zenoh/zenoh/blob/1.7.2/zenoh/src/net/protocol/linkstate.rs),
  [`protocol/gossip.rs`](https://github.com/eclipse-zenoh/zenoh/blob/1.7.2/zenoh/src/net/protocol/gossip.rs),
  [`runtime/orchestrator.rs`](https://github.com/eclipse-zenoh/zenoh/blob/1.7.2/zenoh/src/net/runtime/orchestrator.rs)
- **[S4]** Zenoh Protocol Specification v1.0.0, https://spec.zenoh.io/spec/1.0.0/
  (pages: architecture/routing, architecture/topologies, session/interests,
  session/declarations, scouting/index, wire/message-format). Note: its "Edit
  this page" link points to `kydos/zenoh-spec` (Angelo Corsaro, Zenoh's
  originator). It reads as the reference protocol description, but the site does
  not state that Eclipse Zenoh formally publishes it. Where it and the code
  disagree, trust the code.
- **[S5]** Blog, *Zenoh 1.0.0 "Firesong"*: https://zenoh.io/blog/2024-10-21-zenoh-firesong/
- **[S6]** Regions: issue [eclipse-zenoh/zenoh#2224](https://github.com/eclipse-zenoh/zenoh/issues/2224)
  (design + breaking changes), PR [#2096](https://github.com/eclipse-zenoh/zenoh/pull/2096)
  (merged 2026-04-01, shipped in 1.9.0), PR [#2558](https://github.com/eclipse-zenoh/zenoh/pull/2558),
  and blog *Zenoh 1.9.0 "Longwang"*: https://zenoh.io/blog/2026-04-16-zenoh-longwang/
- **[S7]** zenoh-pico README: https://github.com/eclipse-zenoh/zenoh-pico and blog
  *Zenoh-Pico peer-to-peer unicast*: https://zenoh.io/blog/2025-07-11-zenoh-pico-peer-to-peer-unicast/
- **[S8]** Related academic work (see the last section).

## 1. The three roles

[S1] defines the session modes:

- **peer** (default): "applications communicate peer to peer and directly connect
  to each other".
- **client**: keeps a single session with another process, typically a `zenohd`
  router, which provides connectivity to the rest of the system. Aimed at
  constrained devices.
- **router**: routes data on behalf of other applications, enabling mesh
  topologies.

Topology rules from [S1]:

- A peer-to-peer region "must also be deployed in a clique topology where every
  node is connected to all other nodes of the region."
- Routed regions "can be deployed in a mesh topology."
- "By default, router nodes never try to connect to each other automatically";
  router-to-router links come from `connect.endpoints`. Also
  `scouting.multicast.autoconnect.router = []` in [S2].

The clique requirement follows from the code (section 4.1): a plain peer never
forwards a message it received from one peer to another peer.

## 2. Discovery: scouting and gossip

Scouting finds *endpoints*. It does not route data. [S4/scouting]: "Scouting
only discovers endpoints — it does not establish a Zenoh session." After a
HELLO, the discoverer opens a unicast transport (INIT/OPEN handshake) to one of
the advertised locators.

### 2.1 Multicast scouting

- SCOUT and HELLO go over UDP multicast, default `224.0.0.224:7446`, with
  **`ttl: 1`** (one IP hop) [S2]. Nodes matching the SCOUT's WhatAmI matcher
  reply with HELLO (zid, whatami, locators) [S4].
- SCOUT period starts at 1 s and doubles up to 8 s
  (`SCOUT_INITIAL_PERIOD = 1000 ms`, `SCOUT_MAX_PERIOD = 8000 ms`,
  `SCOUT_PERIOD_INCREASE_FACTOR = 2`) [S3 orchestrator.rs].
- `scouting.multicast.autoconnect` (1.10 defaults): router `[]`; peer and client
  `["router","peer","client"]` [S2]. On discovery a peer opens a session to every
  matching node it hears, which is how a peer clique forms on one LAN segment.
  Before 1.9 the peer default was `["router","peer"]` and client `["router"]`,
  and `multicast.listen.client` was `false` [S6].

### 2.2 Gossip scouting

- Purpose [S1]: peers forward the applications and routers they already know to
  newly scouted nodes. "This is useful when multicast communications are not
  available." It still needs an initial entry point (`connect.endpoints`).
- Config [S2]: `gossip.enabled: true`, **`multihop: false`** by default. "When
  true, gossip scouting information are propagated multiple hops to all nodes in
  the local network. When false, gossip scouting information are only propagated
  to the next hop. Activating multihop gossip implies more scouting traffic and a
  lower scalability. It mostly makes sense when using 'linkstate' routing mode
  where all nodes in the subsystem don't have direct connectivity with each
  other." (1.0.0 to 1.7.2 wording). `gossip.target` defaults to
  `["router","peer"]`, and clients are rejected as gossip targets [S3 p2p_peer/mod.rs].
  `autoconnect_strategy` (`always` / `greater-zid`) avoids double connections [S2 1.7.2].
- Mechanism [S3 network.rs, gossip.rs]: gossip reuses the link-state message
  format (`LinkState { psid, sn, zid, whatami, locators, links, link_weights }`,
  carried in an OAM message). Each node bumps its own `sn` when its links change.
  A receiver keeps the highest `sn` per node. With `multihop=false` it records
  only nodes it is directly linked to. Then, if autoconnect allows, it opens a
  session to newly learned locators (`connect_discovered_peer`). So gossip is
  "tell my neighbours who I know so they can connect directly". It builds the
  clique; it does not forward data.

## 3. Declarations and interests (control plane)

### 3.1 Declarations

DECLARE carries one sub-message [S4/declarations]: `D_KEYEXPR` / `U_KEYEXPR`
(session-local numeric aliases for key expressions), `D_SUBSCRIBER` /
`U_SUBSCRIBER`, `D_QUERYABLE` / `U_QUERYABLE` (with `complete` flag and a hop
`distance`), `D_TOKEN` / `U_TOKEN` (liveliness), and `D_FINAL`. Entity ids and
ExprIds are scoped to a single session. Undeclares carry the key expression so
routers need no reverse index.

Propagation rules [S4/routing]:

- "A Router MUST propagate declarations to all connected Routers, Peers, and
  Clients" (except the session it came from).
- "A Peer MUST propagate declarations to its directly connected neighbours."
- "A declaration MUST NOT be forwarded back to the session from which it
  arrived." A NodeId extension identifies the last forwarder for loop
  prevention. "A router MUST NOT forward a declaration for an entity it has
  already advertised to a given session."

### 3.2 Interests (since 1.0.0)

INTEREST (network msg 0x19) [S4/interests] has an `id`, a mode, an options byte
and an optional key expression:

| Mode | Meaning |
|---|---|
| `Current` | Reply with a snapshot of matching declarations, then `D_FINAL`. |
| `Future` | Push future matching declares/undeclares. No snapshot. |
| `CurrentFuture` | Snapshot, then `D_FINAL`, then future updates until `Final`. |
| `Final` | Cancel interest `id`. |

The options bits select kinds: K (keyexprs), S (subscribers), Q (queryables),
T (tokens). R restricts the interest to one key expression. A (aggregate) asks
for one representative declaration instead of one per entity. Snapshot DECLAREs
carry `I=1` and the `interest_id`. Late joiners get state by sending an INTEREST
and receiving DECLAREs followed by `D_FINAL` [S4/routing].

What 1.0.0 changed [S5]: before 1.0, "all subscribers, queryables and liveliness
tokens declarations were propagated to all nodes of the system". From 1.0 they
"are not propagated any more to clients and peers subsystems". So writer-side
filtering can't happen in clients and peers by default. Clients and peers send
"all publications, queries and liveliness queries" to "the nearest router".
Declaring a publisher on a key expression turns writer-side filtering back on
for that key (the session sends an INTEREST for it). zenoh-pico clients use
interests so publishers "start sending messages on the network only once at
least one subscriber is detected".

What the code does on a new peer↔peer face [S3 p2p_peer/mod.rs]: it registers an
**initial interest** (`INITIAL_INTEREST_ID = 0`, `InterestOptions::ALL`). Until
that interest is finalized (the remote's `D_FINAL` has arrived), locally
originated publications go to the face whether or not a matching subscriber is
known [S3 p2p_peer/pubsub.rs `compute_data_route`]. This guards against loss
during discovery. `routing.interests.timeout` (default 10 000 ms) bounds the wait.
"The expiration of this timeout implies that the discovery protocol might be
incomplete, leading to potential loss of messages, queries or liveliness
tokens" [S2].

## 4. Data plane: how a PUT reaches a subscriber

General rule [S4/routing]: routing is "declaration-driven: data messages are
forwarded only along paths established by subscriber, queryable, and token
declarations". A PUSH goes to every session with a subscriber whose key
expression *intersects* the PUSH key expression, never back to the session it
came from. Queries use the same tables, with targets BestMatching / All /
AllComplete. Replies retrace the request path by `request_id`, and intermediate
routers MAY aggregate `RESPONSE_FINAL`.

Each role is a different "HAT" (Hierarchical Abstract Topology) module in the
code [S3].

### 4.1 Peer, `peer_to_peer` mode (the only peer mode since 1.9)

From `p2p_peer/pubsub.rs::compute_data_route` [S3], a face is added to the route
only if `source_type == Client || face.whatami == Client`. The local session
counts as a client-side face. Consequences:

- A peer sends its own application's publications **directly** to each connected
  peer that declared a matching subscriber, or that hasn't finished the initial
  interest.
- A publication **received from a peer is delivered only to local / client
  faces. It is never relayed to another peer.** So there is no multi-hop
  delivery inside a peer region, and the region must be a clique (section 1).
- Subscriber declarations get the same treatment
  (`propagate_simple_subscription_to`): a peer forwards a declaration only when
  the source or the destination is a client.
- In zenoh-pico [S7], "peer-unicast nodes do not route traffic": every received
  message goes to the API, and every API message goes to all connected peers.

### 4.2 Peer, `linkstate` mode (Zenoh ≤ 1.8, removed in 1.9)

Up to 1.8 peers could set `routing.peer.mode: "linkstate"`. "This option needs
to be set to the same value in all peers and routers of the subsystem" [S2 1.7.2].
Mechanism [S3 network.rs, linkstate_peer/pubsub.rs]:

1. **Topology flooding.** Each node floods `LinkState` records (its zid,
   locators, sequence number `sn`, and neighbour list with optional `u16`
   weights, default 100) over OAM. Receivers keep the newest `sn` per node and
   build an undirected graph of the whole subsystem.
2. **Per-source shortest-path trees.** `compute_trees()` runs Bellman-Ford from
   **every** node in the graph. For each tree root it stores this node's
   `parent`, its `children`, and `directions[dest]` (next hop toward each
   destination). It recomputes whenever the graph changes.
3. **Declaration propagation.** A subscriber declaration is "sourced": it is
   sent down the children of the declaring node's tree
   (`send_sourced_subscription_to_net_children`), tagged with the tree id
   (NodeId). Every node learns which remote node hosts which subscriber.
4. **Data forwarding.** For a PUT arriving with NodeId = source tree `s`, the
   node looks up each remote node hosting a matching subscriber and forwards to
   `trees[s].directions[subscriber_node]`, which de-duplicates by face. That is
   source-rooted shortest-path multicast. Locally attached clients also get a
   copy.
5. **Topology changes.** `pubsub_tree_change` re-sends subscriptions down newly
   gained tree children. `remove_link` / `remove_detached_nodes` drop
   unreachable nodes and their declarations.

Linkstate peers still needed unicast transport sessions to their graph
neighbours. Multihop gossip "mostly makes sense" with this mode [S2].

### 4.3 Router

Routers run the full link-state protocol above among routers (`routers_net`,
`full_linkstate = true`) [S3 router/mod.rs], with configurable
`routing.router.linkstate.transport_weights` [S2]. Before 1.9, a router also ran
a gossip-level network for peers attached to it, plus **peer failover
brokering** (default `true` up to 1.8): "a router will forward data between two
peers directly connected to it if it detects that those peers are not connected
to each other. The failover brokering only works if gossip discovery is enabled"
[S2 1.0.0/1.7.2]. That is a one-extra-hop relay for an incomplete peer clique.

### 4.4 Client

A client has one upstream (router or peer). It sends all its publications and
queries upstream, with writer-side filtering only for key expressions it has
interest in, i.e. those with declared publishers [S5]. The upstream delivers to
it the data matching the client's subscriber declarations. Clients never forward
between other nodes [S3 client/pubsub.rs: same client-only route predicate].

### 4.5 Multicast transport (data over a multicast group)

Separate from multicast *scouting*, Zenoh has a **multicast transport**. You
listen on a UDP multicast locator, e.g. `udp/224.0.0.123:7447#iface=lo0` in
zenoh-pico [S7].

- JOIN (transport msg 0x07, "multicast only") "is sent periodically on multicast
  transports to advertise session parameters. No handshake is required; any
  node that receives a JOIN can immediately send network messages to that peer."
  It carries zid, whatami, lease, and next sequence numbers [S4/wire]. "Multicast
  communication does not perform any negotiation upon group joining" [S7].
- In the Rust router code, every data route also includes every multicast group
  face **unconditionally**, without declaration filtering
  (`for mcast_group in &tables.mcast_groups { route.insert(...) }`, in both
  `p2p_peer` and `linkstate_peer` `compute_data_route`) [S3].
- zenoh-pico added optional "multicast declarations"
  (`Z_FEATURE_MULTICAST_DECLARATIONS`, off by default). It lets publishers wait
  for a subscriber, but "all existing nodes must redeclare all key expressions
  and subscriptions whenever a new node joins the network", which can cause
  congestion [S7 blog].
- Mixing client and multicast peers needs a router that listens on both, and
  "the zenoh router will take care of forwarding" [S7 README].

The multicast transport is the Zenoh mechanism closest to a one-hop broadcast
medium. It is still one-hop: nothing in it relays.

## 5. Regions (Zenoh 1.9+, current)

[S6] replaces the fixed router / peer / client three-layer model with a hierarchy
of **regions** connected by **gateways**:

- Each node has a `north` region (`region_name`, ≤ 32 bytes) and indexed
  `south:<n>:<client|peer|router>` subregions, set by `gateway.south` filters on
  `modes`, `interfaces`, `zids` and `region_names`. The `"auto"` preset
  reproduces the old hierarchy: "puts peers and clients south of routers and
  client south of peers." "Router regions should not be deployed south of
  non-router regions." The tree "is organized to avoid loops and to support the
  interest protocol" [S6 blog].
- Breaking changes [S6 #2224]: "`routing.peer` is removed—all peers now operate
  in peer-to-peer mode". "Removed peer failover brokering: users are encouraged
  to use multiple peer subregions when peers don't form a clique."
  `routing.router.peers_failover_brokering` is removed.
- Within a peer region the clique rule still holds. The blog notes that
  connections grow quadratically with peer count. Peers connected to multiple
  gateways need gossip enabled "so gateways can de-duplicate data sent
  upstream". PR #2558 confirms that gateways use the single-hop gossip protocol
  with south-bound peers, not full linkstate.
- Routers keep full link-state among themselves (`routing.router.linkstate` is
  the only remaining routing block in 1.10.2 besides `interests`) [S2 1.10.2].

So in current Zenoh, **multi-hop forwarding inside the Zenoh layer exists only
between routers, or along the region tree via gateways**. Both run over
configured or scouted unicast sessions. A flat set of mobile peers that are not
all in mutual range has no in-Zenoh multi-hop path unless some nodes act as
routers or gateways.

## 6. Prior work on Zenoh over multi-hop / MANET / UAV / mesh

No primary source found describes Zenoh itself acting as a MANET routing
protocol. The deployments found run Zenoh on top of an IP-level mesh that does
the multi-hop routing.

- **Chovet et al., "Performance Comparison of ROS2 Middlewares for Multi-robot
  Mesh Networks in Planetary Exploration", arXiv:2407.03091 (2024).** Compares
  FastRTPS, CycloneDDS and Zenoh (rmw_zenoh) over a Mikrotik 2.4 GHz Wi-Fi mesh
  using **HWMP+** (layer-2 routing). Two rovers, a lander and a static antenna;
  one rover acts as a relay, and the topology moves from a square to a line. Zenoh
  showed "reduced delay, reachability, and CPU usage". The authors note Zenoh
  "relies on a router to be functional". Zenoh mode details are not given.
  https://arxiv.org/abs/2407.03091
- **Imran et al., "From the Lab to the Theater: An Unconventional Field Robotics
  Journey", arXiv:2404.07795 (2024).** A heterogeneous swarm including flying
  robots uses Zenoh with all robots' gossip messages on a single topic, about
  5 bytes of Zenoh overhead per packet and under 250 B of gossip per node.
  "Stable to swarms with up to 13 nodes". Mode, transport and multi-hop are not
  stated. https://arxiv.org/abs/2404.07795
- **"A Topic Centric Communication Architecture for Drone Swarms: Zenoh-based
  drone network over an Optimized BATMAN-adv Mesh"**, IEEE Xplore doc 11497816.
  According to the abstract snippet returned by search, it tunes BATMAN-adv
  (layer-2 mesh) hop penalty and metrics and replaces MAVLink polling with Zenoh
  pub/sub through a MAVSDK–Zenoh bridge, reporting an end-to-end latency
  reduction of more than 80%. **Not verified**: the page returned HTTP 418 to
  the fetcher, so the authors, year and details are unconfirmed.
  https://ieeexplore.ieee.org/abstract/document/11497816/
- **Corsaro et al., "Zenoh: Unifying communication, storage and computation from
  the cloud to the microcontroller", DSD 2023.** The canonical Zenoh paper,
  cited by the work above. It was not read for this note.
- **rmw_zenoh** (ROS 2) disables multicast scouting by default and expects a
  router. This matters for anyone comparing against ROS-based UAV stacks.
  https://github.com/ros2/rmw_zenoh/blob/jazzy/docs/design.md

## 7. Emulation-relevant facts (by mechanism)

Mapped against the GrADyS medium. `CommunicationMedium` has `transmission_range`
(default 60 m), `delay` and `failure_rate`. BROADCAST reaches only in-range nodes.
SEND is point-to-point and also range-checked (`can_transmit`,
`gradysim/simulator/handler/communication.py`). Range and loss are evaluated
independently per destination at send time, and the sender gets no delivery
feedback, so there is no native link-layer ACK or link-up/down signal. These are facts about what each
Zenoh mechanism *assumes*, not design choices.

| Mechanism | What it assumes of the network | Relation to a range-limited broadcast medium |
|---|---|---|
| Multicast scouting (SCOUT/HELLO, TTL 1, 1→8 s backoff) | One-hop multicast reachability | Maps directly to a one-hop BROADCAST beacon. Discovers only in-range nodes. |
| Gossip scouting, `multihop=false` | Sessions to neighbours exist | Neighbour list exchange, one hop. Builds a clique, but only where nodes are in mutual range. |
| Gossip scouting, `multihop=true` | Flooding over existing sessions | Flooded `(zid, sn, links)` records. Sequence-numbered, so stale updates are ignored. |
| Unicast session (INIT/OPEN, lease, KEEP_ALIVE) | Stable bidirectional link | Must be emulated over SEND. Mobility breaks links, which surfaces as lease expiry. |
| Multicast transport (JOIN, no handshake) | One-hop multicast group | Closest native analogue to BROADCAST. Data goes to the group unfiltered (Rust) or with optional redeclare-on-join (pico). One hop only. |
| Peer `peer_to_peer` routing | Full clique among peers | No relaying of peer-received data. In a partially connected topology, out-of-range peers never receive. |
| Peer/router `linkstate` (peer variant removed in 1.9) | Flooded topology + Bellman-Ford trees per source | Gives multi-hop delivery over an arbitrary connected graph. Needs topology flooding and tree recomputation on every link change, which is costly under mobility. |
| Router failover brokering (removed in 1.9) | Gossip on; router linked to both peers | One-hop relay patch for an almost-clique. |
| Regions / gateways (1.9+) | Hierarchical tree, statically configured filters | Assumes a configured hierarchy, not an ad-hoc mesh. |
| Declarations + INTEREST (Current/Future/Final, D_FINAL) | Reliable, ordered per-session delivery | Per-neighbour state exchange. Snapshot-on-join suits nodes that come back into range. Loss of `D_FINAL` triggers the 10 s interest timeout. |
| Pre-1.0 "declare to everyone" | Same | Simpler (flood all subscriptions) but explicitly dropped for scalability in 1.0 [S5]. |

Open points this research did not settle:

- Exact JOIN period and default lease for the multicast transport. [S4] says
  only "periodically".
- Whether `linkstate` behaviour in ≤ 1.8 recovered quickly from frequent link
  flaps. No measurements were found.
- Details of the BATMAN-adv + Zenoh drone paper (not retrievable).
