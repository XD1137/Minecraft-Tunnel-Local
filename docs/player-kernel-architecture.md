# PlayerKernel Architecture

> Status: architecture proposal and audit baseline.
> Scope: NekoProxy unified player kernel.
> Runtime changes: none. This commit adds documentation only.

## 1. Purpose and invariants

PlayerKernel is the single owner of the logical player session inside NekoProxy. It coordinates identity, session lifecycle, player state, connection bindings, events, and backend transfer transactions.

Non-negotiable boundaries:

1. **ViaProxy remains the protocol engine.** It negotiates client/backend protocol versions, translates packets, and owns protocol pipelines.
2. **PlayerKernel owns logical player state.** Plugins must not maintain competing player-session registries or independently decide transfer outcomes.
3. **ViaProxy Adapter is the only engine-specific boundary.** Kernel code must not import ViaProxy, Netty, ViaVersion, or NetMinecraft types.
4. **A logical player session is not a TCP connection.** Replacing a backend connection must not implicitly destroy the logical player session.
5. **PlayerKernel initially runs in-process** in the NekoProxy/ViaProxy JVM. It is not a separate process and introduces no IPC.

## 2. Target topology

~~~text
Minecraft client
      |
NekoProxy transport / ingress
      |
ViaProxy protocol engine
  - client protocol negotiation
  - client <-> backend packet translation
  - protocol state and packet pipelines
      |
ViaProxy Adapter  <---- only engine-specific integration
      |
PlayerKernel
  - PlayerDirectory
  - PlayerSession / Identity
  - PlayerState
  - ConnectionRegistry
  - TransferCoordinator
  - EventBus
      |
Backend connection(s): lobby / game / other servers

Extensions:
  Login-Hall / NPC / admin tools
       |
       +---- PlayerKernel public API
~~~

This is a responsibility view, not a claim that the current ViaProxy API already exposes every required operation. The adapter must use only capabilities verified against the pinned ViaProxy version.

## 3. Current repository audit

### Existing foundations

The current NekoGate ViaProxy plugin already provides useful building blocks:

- `NekoGateAPI` exposes `PlayerService`, `EventBus`, `AuthenticationService`, permissions, commands, audit, and display names.
- `NekoGateEvents` defines join, quit, chat, server-chat, command, system-message, whisper, and custom events.
- `ViaProxyChatPlugin` creates the API implementation, loads Java extensions, listens to `ConnectEvent`, and adds a `PlayerActivityPacketHandler` to each `ProxyConnection`.
- `PlayerActivityPacketHandler` waits until both client-to-proxy and proxy-to-server states are PLAY before publishing `PlayerJoin`.
- Its `onDisconnect()` removes per-connection tracking, disconnects the NekoGate authentication session, and publishes `PlayerQuit` for a joined player.
- `NekoGateAuthService` keys authentication state to a generated per-handler connection/session ID.
- `onlinePlayers()` currently scans `ViaProxy.getConnectedClients()` and reads each `ProxyConnection` profile.
- Login-Hall currently intercepts `/ng start` and `/ng exit` and uses ViaProxy's client Transfer Packet flow. NPC `start` delegates into Login-Hall.
- NekoGate-LobbyBridge is a narrow localhost authorization bridge, not a player-session or transfer API.

### Current ownership gaps

| Concern | Current owner | Gap |
|---|---|---|
| Online player discovery | NekoGate scans ViaProxy connected clients | No canonical session registry |
| Per-connection activity | PlayerActivityPacketHandler | Observation handler also creates auth session and emits lifecycle events |
| Authentication | NekoGateAuthService | Session lifetime is tied to handler/connection lifetime |
| Join/quit | PlayerActivityPacketHandler | Events currently follow ProxyConnection close |
| Lobby/game routing | Login-Hall packet handler | Routing and transfer policy live outside a shared player service |
| NPC start | Login-Hall-NPC -> Login-Hall | NPC depends on another plugin's transfer entry point |
| Protocol translation | ViaProxy / ViaVersion | Correctly belongs to the protocol engine |

### Critical lifecycle distinction

Today, `ConnectEvent` creates a `PlayerActivityPacketHandler` for a `ProxyConnection`, and the client channel close-future calls `onDisconnect()`. This is a valid connection-observation lifecycle, but it is not sufficient as the logical player lifecycle for seamless backend switching.

The existing Login-Hall Transfer Packet flow asks the client to reconnect. It creates a new proxy connection and is not an implementation of seamless internal transfer.

## 4. Module boundaries

Suggested Gradle/module layout (names are provisional):

~~~text
player-kernel-api/
  engine-neutral interfaces and immutable models

player-kernel-core/
  session registry, lifecycle, state machine, transfer coordinator

player-kernel-viaproxy/
  ViaProxy / Netty / ViaVersion adapter

nekogate-compat/
  compatibility facade for existing NekoGateAPI

nekogate-viaproxy-plugin/
  plugin bootstrap, commands, persistence, extension loading
~~~

The first implementation may keep source sets in the existing repository if a multi-project Gradle split adds unnecessary build complexity. Package and dependency boundaries must still be enforced.

Dependency direction:

~~~text
extensions -> player-kernel-api
player-kernel-core -> player-kernel-api
player-kernel-viaproxy -> player-kernel-api + ViaProxy APIs
plugin bootstrap -> core + ViaProxy adapter
~~~

Forbidden: `player-kernel-api` and `player-kernel-core` importing ViaProxy, ViaVersion, Netty, NetMinecraft, Bukkit/Paper, or plugin implementation classes.

## 5. Core domain model

### PlayerIdentity

Logical identity known to the proxy:

- UUID, when authoritative and available;
- normalized username;
- optional authenticated NekoGate account ID;
- identity provenance (online-mode profile, offline-mode profile, or explicitly verified account).

Do not use username alone as a permanent identity key. Do not silently equate offline-mode UUIDs with online-mode UUIDs.

### PlayerSession

One logical visit to NekoProxy, independent of a specific backend socket:

- immutable `sessionId`;
- `PlayerIdentity`;
- lifecycle: `CONNECTING`, `ACTIVE`, `TRANSFERRING`, `DISCONNECTING`, `CLOSED`;
- created/activated/closed timestamps;
- current route and backend binding;
- monotonically increasing binding generation to fence stale callbacks;
- connection capability snapshot;
- authenticated account reference (never password material).

Reconnect semantics must be explicitly defined. Continuation must never be inferred from username alone.

### ConnectionBinding

Replaceable association between a logical session and engine-owned connections:

- client-side connection handle;
- active backend connection handle;
- optional pending backend connection handle;
- generation number;
- protocol/connection state snapshots;
- adapter-defined opaque handles.

The kernel stores opaque handles only. It does not own Netty channels or manipulate ViaProxy packet handlers directly.

### PlayerState

Typed, namespaced state with explicit lifetime:

- session-scoped: cleared when the logical session closes;
- backend-scoped: replaced/cleared after successful backend switch;
- identity-scoped: persisted independently of a connection;
- transfer-scoped: exists only while a transfer transaction is active.

Avoid one global mutable player map with undefined ownership and cleanup rules.

## 6. Public API proposal

Illustrative only; review source/binary compatibility before implementation:

~~~java
public interface PlayerKernel {
    PlayerDirectory players();
    TransferService transfers();
    EventBus events();
}

public interface PlayerDirectory {
    Optional<PlayerSessionView> findBySessionId(PlayerSessionId id);
    Optional<PlayerSessionView> findByUuid(UUID uuid);
    Optional<PlayerSessionView> findByName(String name);
    List<PlayerSessionView> onlinePlayers();
}

public interface TransferService {
    CompletionStage<TransferResult> transfer(
        PlayerSessionId player,
        ServerTarget target,
        TransferOptions options
    );
}

public record TransferResult(
    TransferStatus status,
    String sourceServer,
    String targetServer,
    String reasonCode
) {}
~~~

Extensions receive immutable `PlayerSessionView` snapshots and service interfaces. They never receive mutable internal session objects or ViaProxy `ProxyConnection` references.

Transfer results must distinguish rejected, unsupported, failed-before-commit, rolled-back, recovery-required, and completed operations. A boolean is insufficient.

## 7. TransferCoordinator state machine

~~~text
IDLE
  -> VALIDATING
  -> PREPARING_TARGET
  -> AUTHENTICATING_TARGET
  -> SYNCHRONIZING_PROTOCOL
  -> COMMITTING
  -> COMPLETED

Any pre-commit state -> ABORTING -> ROLLED_BACK
Commit failure -> RECOVERY_REQUIRED
Session disconnect -> CANCELLED
~~~

Required invariants:

1. At most one active transfer per logical session.
2. Every transaction has an ID, deadline, source binding generation, and target.
3. Every asynchronous callback checks the binding generation; stale callbacks cannot mutate current state.
4. The old backend remains authoritative until the commit point.
5. The new backend is not current until the adapter confirms required readiness.
6. Before commit, failure leaves the old backend usable or moves the session into an explicit recovery state.
7. A client-facing disconnect is never a hidden side effect of an internal transfer.
8. Unsupported engine capabilities are reported explicitly; no silent fallback to client Transfer Packet.

## 8. ViaProxy adapter contract and feasibility gate

The adapter needs explicit capabilities:

- inspect client/backend connection state;
- establish a second backend connection for the same logical player;
- perform backend login, forwarding, and authentication;
- initialize an independent protocol pipeline for the new backend;
- buffer or gate traffic during transition;
- coordinate LOGIN, CONFIGURATION, PLAY, registry, and dimension synchronization;
- replace the active backend route while retaining the client-facing channel;
- close the old backend only after successful commit;
- abort and dispose a pending backend without closing the client.

**Do not assume ViaProxy 3.4.14 or 3.5.0 exposes this complete capability through a stable public plugin API.**

Before implementing the coordinator, inspect the exact pinned ViaProxy source/API and prove the adapter can perform these operations without copying private connection/handler implementations or mutating private fields reflectively.

If a capability is missing, preferred order:

1. request a minimal, generic upstream extension point from ViaProxy;
2. isolate temporary integration inside `player-kernel-viaproxy`;
3. do not fork or duplicate the entire ViaProxy connection pipeline;
4. do not label client reconnect/Transfer Packet behavior as internal transfer.

## 9. Migration plan

### Phase 0 — audit and contract (current)

- document connection/session ownership;
- pin the exact production ViaProxy version;
- map connection creation, login, PLAY activation, backend close, client close, and transfer paths;
- define engine-neutral API and lifecycle semantics;
- design state-machine tests before wiring real connections.

### Phase 1 — kernel skeleton

- add API/core module or strict package boundary;
- implement session IDs, immutable views, lifecycle state machine, event contracts, and connection binding registry;
- do not change existing routing or client Transfer Packet behavior;
- add diagnostics for duplicate sessions, stale callbacks, and illegal transitions.

### Phase 2 — compatibility facade

- make existing NekoGate `PlayerService` delegate to PlayerKernel;
- preserve NekoGate API v1.6 behavior;
- move logical join/quit ownership out of the activity/audit packet handler;
- keep packet activity observation as an adapter/event producer only;
- migrate authentication to explicit session binding semantics after reconnect behavior is tested.

### Phase 3 — plugin migration

- add one transfer API to PlayerKernel;
- change Login-Hall `/ng start` and `/ng exit` to request transfers through it;
- change NPC `start` to call the same API;
- keep explicit native Transfer Packet actions separate and opt-in;
- remove duplicate route/session state only after all callers migrate.

### Phase 4 — internal transfer

- complete the ViaProxy adapter capability proof;
- implement target preparation and commit/rollback;
- add integration tests with controllable mock backends;
- test protocol versions, auth forwarding, CONFIGURATION, registry/dimension transitions, plugin messages, resource packs, cookies, and failure paths;
- enable behind a feature flag until soak-tested.

## 10. Test strategy

Minimum tests before production activation:

- session lifecycle and idempotent close;
- identity collisions and offline/online UUID separation;
- stale callback fencing by binding generation;
- concurrent transfer requests;
- target unavailable / connection refused;
- target authentication rejected;
- failure before commit and rollback;
- failure during commit / recovery-required result;
- client disconnect during every transfer state;
- duplicate ConnectEvent and duplicate close callbacks;
- old backend remains active until commit;
- successful internal transfer does not close client channel;
- API compatibility tests for existing extensions.

Compile/check alone does not validate these behaviors. The kernel needs unit tests and adapter-level integration tests.

## 11. Non-goals

- Reimplement Minecraft protocol translation in PlayerKernel.
- Make Rust NekoProxy parse or rewrite gameplay packets.
- Make PlayerKernel a separate network service in the first iteration.
- Copy ViaProxy `ProxyConnection`, `Client2ProxyHandler`, or `Proxy2ServerHandler` into NekoProxy.
- Treat the existing client Transfer Packet reconnect flow as seamless backend switching.
- Rewrite all plugins before the kernel API and compatibility plan are stable.

## 12. Open engineering questions

These require source inspection or executable prototypes, not guesses:

1. Which exact ViaProxy artifact/version is the production baseline? The current plugin build declares 3.4.14; earlier investigations also referenced 3.5.0.
2. Does the selected version expose a supported way to create a second backend connection while retaining the original client channel?
3. Which login/forwarding modes must be supported (online-mode, offline-mode, modern forwarding, backend-specific auth)?
4. Can the client protocol pipeline be safely rebound to a different backend protocol state without disconnecting the client?
5. What is the logical session policy for backend reconnects, proxy reconnects, and duplicate login attempts?
6. Which player state is portable across servers, and which must be reset by the destination backend?

No internal-transfer implementation should begin until questions 1–4 have verified answers.
