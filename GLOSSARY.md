# Glossary

**Node**: a participant in the simulated network, typically representing a UAV or a ground station. Each node runs exactly one protocol.

**Protocol**: the user-written, event-driven logic a node runs. It reacts to initialization, incoming packets, timers and telemetry, and acts on the world only through its provider.

**Plugin**: a reusable helper a protocol attaches to itself to gain higher-level behaviour (consensus, mission following, pub/sub), built solely on the primitives the provider offers. Because it touches nothing below the protocol, a plugin works in every execution mode.
_Avoid_: extension (that is a simulator-side add-on, not protocol-side), handler.

**Execution mode**: an environment a protocol can run in unchanged: the pure-Python simulator, OMNeT++ integrated mode, or real-world deployment.

**Communication medium**: whatever carries a node's point-to-point sends and broadcasts to other nodes, with its range, delay and loss. In the Python simulator it is the communication handler; in other execution modes it is the real or OMNeT++ network.

**Zenoh plugin**: a plugin that makes a set of nodes behave as a Zenoh network: protocols publish and subscribe by key expression, and the plugin carries that traffic over the communication medium. It emulates Zenoh's semantics; it does not run the real Zenoh stack.
_Avoid_: Zenoh handler, Zenoh transport.
