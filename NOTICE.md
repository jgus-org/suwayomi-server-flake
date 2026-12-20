# Upstream and distributed artifacts

| Artifact | Licence & Notifications |
| --- | --- |
| This flake: the Nix around the build, the `tachidesk-server` launcher, these documents | [MIT](LICENSE.md) |
| [Suwayomi-Server](https://github.com/Suwayomi/Suwayomi-Server) release jar at the revision `pin.nix` selects, fetched by hash and installed unmodified | [MPL-2.0](https://github.com/Suwayomi/Suwayomi-Server/blob/v2.4.2373/LICENSE), upstream's own licence. MPL-2.0 §3.2, "Distribution of Executable Form", conditions distributing the jar on the covered Source Code Form being made available and recipients being told how to get it, and §3.4 forbids altering the notices inside it, so a distributor of this output carries both duties |
| nixpkgs `jdk25_headless`, the runtime the launcher invokes | [GPL-2.0-only](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5.1+2/LICENSE), as recorded by the locked nixpkgs |
