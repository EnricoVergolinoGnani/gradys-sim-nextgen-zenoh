# zenoh-python API shape (research for issue #5)

**Question:** What does the current zenoh-python API look like (session, declarations, put/delete, get/Reply, Sample, Query, handlers, liveliness, undeclare, QoS), and which parts are inherently blocking or threaded?

**Version researched:** `eclipse-zenoh` **1.10.2**, the latest on PyPI. It was released on GitHub on 2026-10-28. The previous releases were 1.10.1 (2026-09-07), 1.10.0 (2026-08-14) and 1.9.0 (2026-04-10).

This document reports facts only. It does not design the plugin API.

## Sources (primary)

- **[S1] Type stubs shipped in the wheel:** `zenoh/__init__.pyi`, `zenoh/handlers.pyi` and `zenoh/ext.pyi` in `eclipse_zenoh-1.10.2-cp39-abi3-win_amd64.whl` from PyPI. The same files are in the repo at tag `1.10.2`: https://github.com/eclipse-zenoh/zenoh-python/blob/1.10.2/zenoh/__init__.pyi. All signatures below are copied from these stubs.
- **[S2] Binding source:** https://github.com/eclipse-zenoh/zenoh-python/blob/1.10.2/src/handlers.rs, `src/session.rs` and `src/utils.rs`.
- **[S3] Concepts docs:** https://zenoh-python.readthedocs.io/en/latest/concepts.html.
- **[S4] Official examples:** https://github.com/eclipse-zenoh/zenoh-python/tree/1.10.2/examples, specifically `z_sub.py`, `z_get.py` and `z_queryable.py`.
- **[S5] Zenoh default config:** https://github.com/eclipse-zenoh/zenoh/blob/1.10.2/DEFAULT_CONFIG.json5.
- **[S6] PyPI:** https://pypi.org/project/eclipse-zenoh/.

The Python API is a binding over the Rust crate. The Python docs tell readers to also consult the Rust reference at https://docs.rs/zenoh [S3].

Notation:

- `_IntoKeyExpr = KeyExpr | str`
- `_IntoZBytes = Any`. In practice this means `bytes | bytearray | str | ZBytes`; `zenoh.ext.z_serialize` covers other types.
- `_IntoEncoding = Encoding | str`
- `_IntoSelector = Selector | KeyExpr | str`
- `_IntoParameters = Parameters | dict[str, str] | str`

The stubs mark some members `@_unstable` [S1].

---

## 1. `zenoh.open` and `Config`

```python
def open(config: Config, *, timestamp_callback: Callable[[TimestampContext], bytes] | None = None) -> Session

class Config:
    def __new__(cls) -> Config                     # default config
    @classmethod from_env(cls) -> Config           # path from $ZENOH_CONFIG
    @classmethod from_file(cls, path: str | Path) -> Config
    @classmethod from_json5(cls, json: str) -> Config
    def get_json(self, key: str) -> Any
    def insert_json5(self, key: str, value: Any)   # e.g. insert_json5("mode", '"client"')
```

- Config uses the Zenoh JSON5 schema. Defaults include `mode: "peer"` and `queries_default_timeout: 10000` (ms) [S5].
- The docs recommend opening the session as a context manager (`with zenoh.open(conf) as session:`). They warn that without this or an explicit `close()`, "the script may hang on exit" [S3].
- Other module-level functions [S1]:
  - `zenoh.scout(handler=None, what=None, config=None) -> Scout`, for discovery.
  - `zenoh.init_log_from_env_or(level)` and `try_init_log_from_env()`.

## 2. `Session`

```python
class Session:  # context manager
    info: SessionInfo                      # property: zid(), routers_zid(), peers_zid(), transports(), links()
    def zid(self) -> ZenohId
    def close(self)                        # undeclares everything declared by the session
    def is_closed(self) -> bool
    def undeclare(self, obj: KeyExpr)
    def new_timestamp(self) -> Timestamp   # current time + session ZenohId
    def declare_keyexpr(self, key_expr) -> KeyExpr   # routing optimization only
    def put(...); def delete(...); def get(...)
    def declare_publisher(...) -> Publisher
    def declare_subscriber(...) -> Subscriber[...]
    def declare_queryable(...) -> Queryable[...]
    def declare_querier(...) -> Querier
    def liveliness(self) -> Liveliness
```

After `close()`, "every Subscriber and Queryable declared will stop receiving data, and further attempts to publish or query will result in an error". Undeclaring an entity after the session has closed is a no-op [S1].

## 3. Put and delete

```python
Session.put(key_expr, payload, *, encoding=None, congestion_control=None, priority=None,
            express=None, attachment=None, timestamp=None, timestamp_instrumentation=None,
            allowed_destination: Locality | None = None, source_info=None)
Session.delete(key_expr, *, congestion_control=None, priority=None, express=None,
               attachment=None, timestamp=None, timestamp_instrumentation=None,
               allowed_destination=None, source_info=None)
```

- Both are documented as "a shortcut for declaring a Publisher and calling put/delete on it" [S1].
- A `delete` makes subscribers receive a `Sample` with `kind == SampleKind.DELETE` and an empty payload [S1][S3].
- The docs describe two semantics for publishing: "a sequence of values" or "updating a single value per key". A delete signals that the key "is no longer associated with any value" [S3].

## 4. Publisher (and its QoS parameters)

```python
Session.declare_publisher(key_expr, *, encoding=None, congestion_control=None, priority=None,
                          express=None, reliability=None, allowed_destination=None) -> Publisher

class Publisher:  # context manager; "automatically undeclared when dropped"
    key_expr: KeyExpr; encoding: Encoding; congestion_control: CongestionControl
    priority: Priority; reliability: Reliability (unstable); matching_status: bool
    def put(self, payload, *, encoding=None, attachment=None, timestamp=None,
            timestamp_instrumentation=None, source_info=None)
    def delete(self, *, attachment=None, timestamp=None, timestamp_instrumentation=None, source_info=None)
    def undeclare(self)
    def declare_matching_listener(self, handler=None) -> MatchingListener[...]
```

The QoS is fixed when the publisher is declared. `Publisher.put` accepts only `encoding`, `attachment`, `timestamp` and `source_info`; it has no QoS parameters [S1].

**QoS enums** [S1]:

- **`CongestionControl`**: `DROP` (the default), `BLOCK`, and `BLOCK_FIRST` (unstable). This setting controls what happens "when transmitting a message in a node with a full queue".
  - `DROP`: the message "may be dropped".
  - `BLOCK`: the node "will wait for queue to progress".
- **`Priority`**: `REAL_TIME`, `INTERACTIVE_HIGH`, `INTERACTIVE_LOW`, `DATA_HIGH`, `DATA` (the default), `DATA_LOW` and `BACKGROUND`. `MAX` is `REAL_TIME` and `MIN` is `BACKGROUND`.
- **`Reliability`** (unstable): `BEST_EFFORT` ("messages may be lost") or `RELIABLE` ("guaranteed to be delivered").
- **`express: bool`**: "If true, the message is not batched during transmission, in order to reduce latency."
- **`Locality`**: `SESSION_LOCAL`, `REMOTE` or `ANY` (the default). It is used as `allowed_destination` on publishers and queriers, and as `allowed_origin` on subscribers and queryables.

**Matching:** `MatchingStatus.matching: bool` is true if there are subscribers matching the publisher (or queryables matching the querier). The listener sends a notification "each time the matching status ... changes" [S1][S3].

## 5. Subscriber

```python
Session.declare_subscriber(key_expr, handler=None, *, allowed_origin: Locality | None = None)
    -> Subscriber[Handler[Sample]]     # handler None / DefaultHandler / FifoChannel / RingChannel
    -> Subscriber[_H]                  # handler = (callback, _H)
    -> Subscriber[None]                # handler = callable

class Subscriber(Generic[_H]):  # context manager; "automatically undeclared when dropped"
    key_expr: KeyExpr; handler: _H
    def undeclare(self)
    def try_recv(self) -> Sample | None   # only when _H is Handler[Sample]
    def recv(self) -> Sample              # blocking
    def __iter__(self)                    # blocking iteration
```

## 6. `Sample` (all read-only properties)

| field | type | notes |
|---|---|---|
| `key_expr` | `KeyExpr` | the key the sample was published on, not the subscriber's possibly-wildcard key |
| `payload` | `ZBytes` | `.to_bytes()`, `.to_string()`, `bytes(...)`, `len(...)` |
| `kind` | `SampleKind` | `PUT` or `DELETE` |
| `encoding` | `Encoding` | MIME-like `type/subtype[;schema]`, with many predefined constants such as `ZENOH_BYTES` and `APPLICATION_JSON` |
| `timestamp` | `Timestamp \| None` | an NTP64 time plus a unique id; present when the publisher or router added one |
| `congestion_control` | `CongestionControl` | |
| `priority` | `Priority` | |
| `express` | `bool` | |
| `attachment` | `ZBytes \| None` | user metadata |
| `source_info` | `SourceInfo \| None` | unstable; holds `source_id: EntityGlobalId` and `source_sn` |
| `timestamp_stack` | `TimestampStack \| None` | unstable; Send/Route/Receive interception records |

Source: [S1]. A `Sample` has no public constructor; the stubs define no `__new__`.

`Timestamp(time: datetime | NTP64, id)` has the methods `get_time()`, `get_time_as_ntp64()`, `get_id()` and `get_diff_duration(other)`. Timestamps can be compared and hashed [S1].

## 7. Get, `Reply`, `Querier`

```python
Session.get(selector, handler=None, *, target: QueryTarget | None = None,
            consolidation: ConsolidationMode | None = None, accept_replies: ReplyKeyExpr | None = None,
            timeout: float | int | None = None,   # seconds
            congestion_control=None, priority=None, express=None,
            payload=None, encoding=None, attachment=None, allowed_destination=None,
            source_info=None, cancellation_token: CancellationToken | None = None,
            timestamp_instrumentation=None)
    -> Handler[Reply] | _H | None          # same three handler forms as subscribers

Session.declare_querier(key_expr, *, target=None, consolidation=None, accept_replies=None,
                        timeout=None, congestion_control=None, priority=None, express=None,
                        allowed_destination=None) -> Querier
Querier.get(handler=None, *, parameters=None, payload=None, encoding=None, attachment=None,
            source_info=None, cancellation_token=None, timestamp_instrumentation=None)
```

**`Reply`** [S1]:

- `result: Sample | ReplyError`
- `ok: Sample | None`
- `err: ReplyError | None`
- `replier_id: EntityGlobalId | None` (unstable)

**`ReplyError`** has the fields `payload: ZBytes` and `encoding: Encoding` [S1].

**Get semantics** [S1][S3][S5]:

- **Selector:** `"key/expr?p1=v1;p2=v2"`. The parameters are `Parameters`, a multi-map with `get`, `values`, `insert` and so on. Names that start with a non-alphanumeric character are reserved; examples are `_time` (unstable) and `_anyke`.
- **Replies:** each get receives "zero or more" replies, one per matching queryable. `get` returns at once with a handler, and iterating the handler ends when the query is finalized, either because every reply has arrived or because the timeout fired. See `z_get.py`: `for reply in session.get(...)` [S4].
- **`timeout`:** when unset, the config value `queries_default_timeout` applies, which is 10000 ms [S5].
- **`QueryTarget`:**
  - `BEST_MATCHING` (the default): "Let Zenoh find the best matching queryable."
  - `ALL`: every matching queryable.
  - `ALL_COMPLETE`: only queryables declared `complete=True`.
- **`ConsolidationMode`:**
  - `AUTO` (the default)
  - `NONE`: a key or timestamp may arrive more than once.
  - `MONOTONIC`: drops replies that are older than one already sent for the same key.
  - `LATEST`: holds back replies and sends only the newest per key.
- **`ReplyKeyExpr`:** `MATCHING_QUERY` (the default) rejects reply keys that do not intersect the query key. `ANY` allows them; it is equivalent to the `_anyke` parameter.
- **`CancellationToken`** (unstable): `cancel()` interrupts the associated gets.

## 8. Queryable and `Query`

```python
Session.declare_queryable(key_expr, handler=None, *, complete: bool | None = None,
                          allowed_origin: Locality | None = None) -> Queryable[...]

class Queryable(Generic[_H]):  # context manager
    key_expr: KeyExpr; handler: _H
    def undeclare(self); def try_recv(self) -> Query | None; def recv(self) -> Query; __iter__

class Query:  # context manager (calls drop() on exit)
    selector: Selector; key_expr: KeyExpr; parameters: Parameters
    payload: ZBytes | None; encoding: Encoding | None; attachment: ZBytes | None
    def accepts_replies(self) -> ReplyKeyExpr
    def reply(self, key_expr, payload, *, encoding=None, congestion_control=None, priority=None,
              express=None, attachment=None, timestamp=None)
    def reply_err(self, payload, *, encoding=None)
    def reply_del(self, key_expr, *, congestion_control=None, priority=None, express=None,
                  attachment=None, timestamp=None)
    def drop(self)
```

Semantics [S1]:

- **Which key to reply on:** reply on a concrete key that the queryable serves, not on `query.key_expr`, which may contain globs.
- **QoS on replies:** the `congestion_control` and `priority` parameters of `reply` and `reply_del` are **deprecated and ignored**. "Response QoS now automatically matches the original query's QoS."
- **Finalization:** "The query will only be finalized when all query instances (one per queryable matched) are dropped. Finalization is required to not have query hanging on the querier side." The docs advise calling `drop()` or using `with query:` because "Python finalizers are not reliable". After `drop()`, any method call on the query raises an exception.
- **Multiple replies:** the API places no stated limit on how many times one query can be replied to. Each `reply`/`reply_del`/`reply_err` call produces one `Reply` at the querier.

## 9. Liveliness

```python
liv = session.liveliness()
liv.declare_token(key_expr) -> LivelinessToken       # .undeclare(), context manager
liv.get(key_expr, handler=None, *, timeout=None, cancellation_token=None) -> Handler[Reply] | _H | None
liv.declare_subscriber(key_expr, handler=None, *, history: bool | None = None) -> Subscriber[...]
```

- A token's liveliness "is tied to the Zenoh Session". Remote applications can query live tokens with `get` or subscribe to their appearance and disappearance [S1][S3].
- When a token appears, subscribers receive a `Sample` with kind `PUT`. When it disappears, through `undeclare`, session close, or loss of connectivity, they receive kind `DELETE`. The docs describe these events as "appearance and disappearance" [S3]; the `PUT`/`DELETE` mapping comes from the Rust liveliness docs.
- `history=True` reports the tokens that already exist when the subscriber is declared [S1].
- Loss of connectivity is detected through the transport lease. The default `lease` is 10000 ms [S5].

## 10. Handlers: callbacks and channels

The `handler` argument of `declare_subscriber`, `declare_queryable`, `get`, `Querier.get`, `liveliness.get`, `liveliness.declare_subscriber`, `declare_matching_listener` and `scout` accepts one of three forms [S1][S2][S3]:

1. **`None`, `DefaultHandler()`, `FifoChannel(capacity)` or `RingChannel(capacity)`.** These are channels implemented in Rust. The call returns an object whose `.handler` is `Handler[T]`, which has the methods `try_recv() -> T | None` (non-blocking), `recv() -> T` (blocking) and `__iter__` (blocking).
   - `DefaultHandler` is currently a FIFO with default capacity.
   - **`FifoChannel`:** when the channel is full, "pushing additional items will block until space becomes available". The stubs warn that "a slow consumer can block the underlying Zenoh thread".
   - **`RingChannel`:** when full, "the oldest elements are dropped".
   - An entity declared with a channel is undeclared when its Python object is dropped or when `undeclare()` is called [S3].
2. **A Python callable `f(item)`,** or `zenoh.handlers.Callback(callback, drop=None, *, indirect=True)`. The entity runs in **background mode**: it "remains active even if the returned object goes out of scope" [S3], and in the Rust binding `set_background(true)` [S2]. The return type parameter is `None`. The optional `drop` callable is called when the entity is undeclared.
3. **A `(callback, handler_obj)` tuple.** This form uses a custom Python-side channel. Each item goes to `callback`, and `handler_obj` is exposed as `.handler`. It "has the same performance penalties as the callback API" [S3].

**Callback restriction:** "Calling Zenoh API functions, as well as performing any blocking operations from within a callback is disallowed" [S3].

## 11. Undeclare and lifetime summary

- `Publisher`, `Subscriber`, `Queryable`, `Querier`, `LivelinessToken`, `MatchingListener` and `Session` all have `undeclare()` (or `close()` for the session) and are context managers [S1].
- Channel-based entities are undeclared when they are garbage-collected. Callback-based entities are not; they stay alive until `undeclare()` or `session.close()` [S1][S3].
- `Session.close()` undeclares every entity the session declared [S1].

## 12. Extensions (`zenoh.ext`, mostly unstable)

- **Serialization:** `z_serialize(obj) -> ZBytes` and `z_deserialize(tp, zbytes)`, with fixed-width integer and float wrapper types (`Int8` through `UInt128`, `Float32`, `Float64`) [S1].
- **Advanced publisher:** `declare_advanced_publisher(session, key_expr, *, <publisher QoS>, cache: CacheConfig, sample_miss_detection: MissDetectionConfig, publisher_detection: bool)`.
- **Advanced subscriber:** `declare_advanced_subscriber(...)` with `HistoryConfig`, `RecoveryConfig` and `SampleMissListener`. These add history and retransmission on top of plain pub/sub [S1].

---

## Which parts are inherently blocking or threaded

These findings come from the binding source [S2] and the stubs [S1].

1. **Every API call blocks until the Rust future resolves.** `put`, `delete`, `declare_*`, `get` (the dispatch, not the replies), `close` and `undeclare` all go through `utils::wait(py, builder)`, which runs `py.allow_threads(|| resolve.wait())`. The calls are synchronous; zenoh-python has no async API.
2. **`recv()` and iteration block.** `Handler.recv()` loops on `recv_timeout(CHECK_SIGNALS_INTERVAL)` with the GIL released, checking for signals between attempts. Iterating a `get` result blocks until the query is finalized, which can take up to the timeout (10 s by default). Only `try_recv()` is non-blocking.
3. **Python callbacks run on a separate Python thread per entity.** For a plain callable, or a `Callback` with the default `indirect=True`, the binding creates a Rust `DefaultHandler` channel. It then starts a `threading.Thread` whose target loops `receiver.recv()` and calls the callback for each item. With `indirect=False` (unstable), the callback runs directly on the Zenoh network thread with the GIL held. Either way, a callback runs concurrently with the main program.
4. **Zenoh's own runtime is multi-threaded.** It uses Tokio network threads. Data arrives asynchronously, at wall-clock time and with real network latency.
5. **Several features depend on wall-clock time:**
   - the `get` timeout and `queries_default_timeout`
   - the transport lease that drives liveliness `DELETE` on connectivity loss
   - `Session.new_timestamp()`, which uses current physical time
   - `CongestionControl.BLOCK`, which blocks the sender when queues are full
   - a full `FifoChannel`, which blocks the Zenoh thread
6. **Query finalization depends on object lifetime.** It relies on `Query.drop()` or the Python finalizer, and on the timeout. The binding does not expose a "last reply" event; the querier sees only the end of the handler or channel.

**Parts with no threading or timing dependence:** the pure value types `KeyExpr` (`intersects`, `includes`, `join`, `autocanonize`), `Selector`, `Parameters`, `Encoding`, `ZBytes`, `Timestamp`/`NTP64`, the enums, and `zenoh.ext.z_serialize`/`z_deserialize` [S1].

## Open points not settled by the sources

- **Default capacity of `DefaultHandler`:** it lives in the Rust crate and is not stated in the Python stubs or docs.
- **`ConsolidationMode.AUTO`:** the stub only says "based on queryable's preferences". The Rust docs say AUTO resolves to LATEST unless the selector carries `_time`, but this was not verified at 1.10.2.
