# Internal backend switching design

## Goal

Switch a player's backend while keeping the existing client TCP connection open. The feature must not send the Minecraft Transfer packet and must not ask the client to reconnect.

All callers (NekoGate commands, Login-Hall, NPC extensions, and future extensions) must use one NekoGate API. Caller plugins must not implement protocol or connection switching themselves.

## Maintenance constraint

Do not maintain a long-lived ViaProxy fork and do not copy ViaProxy internals into NekoGate.

The intended split is:

- NekoGate owns the stable transfer API, routing, transaction state, timeout policy, diagnostics, and rollback decisions.
- ViaProxy owns Minecraft protocol translation, backend channel setup, and the active client-session reference.
- A small, generic ViaProxy extension point is preferred over a fork. If upstream changes are not accepted, keep any compatibility adapter isolated and version-gated rather than vendoring core classes.

## Evidence from ViaProxy 3.5.0

- `Client2ProxyHandler` stores its active `ProxyConnection` in a private field. Client packets are processed by that session's packet handlers and forwarded to that session's current backend channel.
- `Proxy2ServerHandler.channelInactive()` closes the frontend client channel unconditionally.
- `ProxySessionCreationEvent` allows a plugin to replace the initial `ProxyConnection`.
- `Proxy2ServerHandlerCreationEvent` allows a plugin to replace the backend packet handler.
- `Proxy2ServerChannelInitializeEvent` allows plugin hooks around backend channel pipeline initialization.
- `ProxyConnection` exposes its packet-handler list, protocol state setters, user-connection setter, and backend connection methods.
- Its parent `NetClient` has a protected `channelFuture`, so a subclass can participate in the connection lifecycle without copying NetClient.
- The normal `LoginPacketHandler` is not a standalone second-login API. It handles the live frontend login exchange and forwards login challenges through the existing frontend session.

## Minimal ViaProxy integration surface

The preferred upstream API should be narrowly scoped and generic:

1. A supported way for the frontend handler to replace its active `ProxyConnection` after a candidate backend session is ready.
2. A supported backend-disconnect policy/hook that lets a retired backend close without closing the frontend client.
3. A documented way to construct and initialize a candidate backend session using the existing ViaProxy protocol pipeline.

Avoid exposing NekoGate-specific classes or route concepts in ViaProxy.

## NekoGate transaction model

A transfer is a transaction with these conceptual states:

- `REQUESTED`: validate player, target and permissions.
- `CONNECTING`: create a candidate backend session without disturbing the active session.
- `AUTHENTICATING`: complete backend login using credentials/session policy supported by the configured proxy mode.
- `CONFIGURING`: complete backend Configuration negotiation and buffer packets that cannot yet be sent to the active client.
- `READY`: candidate backend has reached a state that can be committed.
- `COMMITTING`: pause frontend reads, switch the active backend/session reference, perform the required client-visible world transition, then resume reads.
- `COMPLETED`: retire the old backend without closing the frontend.
- `FAILED`: close only the candidate backend and preserve the old backend when it is still usable.

Every transaction needs a timeout, cancellation handling, a single terminal result, and structured diagnostics. A failure after commit begins must be distinguished from a failure before commit; rollback is only possible while the old backend remains valid.

## Protocol requirements

A successful TCP connection is not a successful backend switch.

The candidate session must have its own ViaVersion `UserConnection` and protocol pipeline. Reusing the old backend's `UserConnection` is invalid because it is bound to the old channel and protocol path.

The implementation must explicitly handle:

- backend login and online/offline forwarding policy;
- encryption and compression;
- Login-to-Configuration and Configuration-to-Play transitions;
- server registry/dimension data and client acknowledgement packets;
- world transition packets and client-visible state reset;
- resource packs, cookies, plugin messages and other stateful configuration packets;
- packet buffering while the candidate is not yet active;
- backend disconnects and errors during every transaction phase.

Do not claim seamless world continuity. The goal is to keep the client connection alive and move it into the target server's world with a valid protocol state.

## Caller API

Login-Hall and NPC should call one asynchronous NekoGate operation and receive a structured result. They must not send `S2CPlayTransferPacket`, manipulate ViaProxy channels, or maintain their own reconnect/redirect implementation.

## Rollout

1. Finalize the minimal ViaProxy extension contract.
2. Implement a ViaProxy-independent NekoGate transfer API and transaction coordinator.
3. Implement the ViaProxy adapter against the supported extension surface.
4. Add tests for state transitions, timeout, cancellation, candidate failure, and retired-backend disconnect.
5. Integrate `/ng start` and NPC `start` through the same API.
6. Test actual client/server combinations, including older clients through ViaVersion.

The existing NekoProxy handshake compatibility behavior (`Intent 3 -> Intent 2`) is unrelated and must remain unchanged.
