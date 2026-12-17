# Cadence for iPhone and iPad (unofficial)

A fork of [Cadence](https://github.com/BattledGamerCF/Cadence) with build tooling that produces a jar intended to run on **iPhone/iPad** launchers for Minecraft Java Edition.

This is a community project. It is not affiliated with or endorsed by the Cadence authors, mcopt, Mojang or Microsoft. Please report iOS problems here, not upstream.

## Requirements

- Minecraft 26.3, Fabric Loader 0.19.5+, Java 25+
- An iOS Minecraft Java launcher that can load native libraries (JIT enabled)
- No Sodium and no `mcopt-metal` in the `mods` folder

## Build

**GitHub Actions**

1. Open the **Actions** tab and enable workflows.
2. Select **Cadence iOS jar** and tap **Run workflow**.
3. Download the `cadence-ios` artifact from the run summary.

**Codemagic**

1. Connect this repository to [Codemagic](https://codemagic.io).
2. Run the `cadence-ios-jar` workflow.
3. Download `*-ios.jar` from the build artifacts.

If a `.jar` is present in `jar/`, the workflow patches that jar and skips building from source.

## Install

1. Remove any older Cadence jar from `mods`.
2. Put `cadence-*-ios.jar` in `mods`.
3. Launch the game.

The `.dylib` files in the artifacts are for debugging. They are already inside the jar.

## How it works

1. Builds Cadence for macOS from this repository.
2. Retargets `libmcmetal.dylib` from macOS to iOS.
3. Links it against `libmcshim.dylib`, which replaces or stubs macOS-only APIs.
4. Removes duplicate dylib dependencies and ad-hoc signs the libraries.
5. Adds the shim installer and FPS unlock hooks, then repacks the jar.

## Added files

| Path | Purpose |
| --- | --- |
| `.github/workflows/cadence-ios.yml` | GitHub Actions build |
| `codemagic.yaml` | Codemagic build |
| `metal/src/main/native/mcshim.mm` | iOS shim for macOS-only APIs |
| `metal/src/main/native/mcopt_unlock.m` | FPS unlock |
| `tools/patch_cadence_jar.sh` | Retargets the native library and patches the jar |
| `tools/UnlockLoader.java` | Loads the FPS unlock library |

## Known limitations

- Experimental. A successful build does not guarantee every feature works on device.
- macOS-only features (desktop OpenGL overlay, power source info, helper app features such as Voice Control) are not expected to work.
- Mods that require the OpenGL renderer may crash.
- Shader pack compatibility varies.

When reporting a bug, include your device, iOS version, launcher and `latest.log`.

## License and credits

Licensed under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) and [CREDITS.md](CREDITS.md).

- [Cadence](https://github.com/BattledGamerCF/Cadence) by the Cadence authors
- [mcopt](https://github.com/noahdunnagan/mcopt) by Noah Dunnagan
- [minecraft-metal-renderer](https://github.com/Kausik-Velaga/minecraft-metal-renderer) by Kausik Velaga (MIT)

The patched jar is modified from upstream as described in "How it works". Keep `LICENSE` and `NOTICE` with any redistribution.
