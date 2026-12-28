# Building NekoGate

## Requirements

- Rust stable toolchain
- JDK 17 or newer for the base NekoProxy/NekoGate build
- JDK 25 or newer only if you also install the optional Login-Hall plugin
- PowerShell on Windows, or Python 3.7+ on Linux/macOS for the ViaProxy updater
- Internet access to GitHub Releases on first launch (or an existing runtime JAR)

## Build and run

From the repository root:

```powershell
cargo build --release
cargo run --release -- --log-level DEBUG
```

By default, NekoProxy starts only its original `--listen` TCP entry point (`0.0.0.0:25565`). It does not bind port `25566` and does not require Login-Hall. The optional second game entry is enabled only when explicitly requested:

```sh
cargo run --release -- --game-listen 0.0.0.0:25566
```

Use this option together with the standalone [Login-Hall plugin](https://github.com/XD1137/Login-Hall). Install its JAR in the ViaProxy `plugins/` directory; that optional plugin requires Java 25+. Without the plugin and without `--game-listen`, the original single-entry proxy mode remains in effect.

## ViaProxy runtime

The NekoGate plugin compiles against the ViaProxy **3.5.1** API. The runtime ViaProxy JAR is not stored in this repository.

At startup, NekoProxy queries the latest stable release from the official [ViaProxy GitHub Releases](https://github.com/ViaVersion/ViaProxy/releases). On first launch it downloads the official Java 17+ JAR into the runtime directory as `ViaProxy.jar`. Later launches check for updates (cached for 24 hours).

Before installation, the updater verifies the GitHub-provided SHA-256 digest, checks the downloaded file size, and validates the ViaProxy main class. Existing JARs are backed up before replacement. If an update fails, the previously installed JAR is retained. If no cached JAR exists, startup stops with an actionable error.

Downloaded runtime files are local-only and ignored by Git:
- `ViaProxy.jar`
- `ViaProxy.jar.update-state.json`
- `ViaProxy.jar.backup.*`

Set `NEKOGATE_DISABLE_VIAPROXY_AUTO_UPDATE=1` to disable update checks. When disabled, a valid `ViaProxy.jar` must already exist in the runtime directory.

## Plugin build

On first launch, NekoProxy automatically downloads Gradle 9.1.0 when it is not already cached, verifies the official SHA-256 checksum, builds the NekoGate plugin, and copies it into the ViaProxy `plugins/` directory. A compatible JDK (17 or newer) is still required.

The plugin also requires the separate [ViaProxy-CommandAPI](https://github.com/XD1137/ViaProxy-CommandAPI) plugin. Build and install that JAR into the same `plugins/` directory before starting NekoProxy.

The plugin control socket binds to loopback only on port 25626.

## Chat injection

The `say` command is handled inside ViaProxy. The plugin creates a System Chat packet using the 1.19.1 protocol model and asks ViaVersion's `VersionedPacketTransformer` to translate and send it for each connected client. This avoids maintaining client-version-specific packet IDs or serializers in Rust.
