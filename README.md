# Bedrock Worlds for ViaFabricPlusPeaks

Bedrock Worlds 0.5.1 is a separate Fabric client mod for Minecraft Java 26.4.1 and Java 25. It works with the regular and Modrinth editions of ViaFabricPlusPeaks 6.11.3 and 6.12.1 and requires Fabric Loader 0.20.1 or newer. For Minecraft 26.4, use [0.5.0](https://github.com/Peaks2000/BedrockWorlds/releases/tag/v0.5.0). For Minecraft 26.3, use [0.4.3](https://github.com/Peaks2000/BedrockWorlds/releases/tag/v0.4.3).

Before opening an older world, back up the instance’s `Bedrock worlds/worlds` folder with Minecraft closed. This update keeps Bedrock Dedicated Server 1.26.70.3. The first launch prompts for a download if that server is missing.

1. Link your Microsoft Bedrock account in ViaFabricPlusPeaks.
2. Open **Singleplayer → Bedrock Worlds → Create New World**. Choose the name, seed, game mode and difficulty.
3. Open **Add-ons → Marketplace** to select owned content from the linked account. World templates supply the map; add-ons and resource packs are enabled on the new world. You can also import server-compatible `.mcaddon` and `.mcpack` files by dropping them on the screen or using **Open Folder**. **Marketplace** is also available directly on the Bedrock Worlds list.
4. Choose **Create World**, then select the world from **Bedrock Worlds**. On first play, review Mojang's terms and approve the dedicated-server download.

Worlds live under `Bedrock worlds/worlds` in Minecraft's game directory. Each world has its own UUID folder, Bedrock database, enabled pack lists and copies of the selected packs. The world generates on first play. The companion starts a private Mojang Bedrock Dedicated Server 1.26.70.3 and uses the linked account for its allowlist and the fork's NetherNet login. When you disconnect or close Minecraft normally, the companion sends the server's `stop` command so the world can save.

## Platform setup

- **Windows x64** runs Mojang's Windows server and requires the matching Windows WebRTC native in ViaFabricPlusPeaks.
- **Linux x64** runs Mojang's Linux server. Mojang supports Ubuntu 22.04 or newer.
- **Apple Silicon macOS** uses Docker Desktop to run Mojang's Linux amd64 server. Start Docker Desktop and make the instance directory available for file sharing. The companion publishes the signaling and gameplay ports to loopback. Docker may pull the Ubuntu 24.04 image on the first run.
- Intel macOS and Linux ARM require additional WebRTC or dedicated-server binaries.

Marketplace selection returns to the world creation screen with the content selected. Choose **Create World** to download and prepare it. The library reads the linked account's Minecraft Marketplace entitlements and published PlayFab catalog. Content receipts are requested with the account's master entity token and device ID. Only content owned by that account is selected, and encrypted files require its active entitlement keys. The companion prepares those files locally for BDS without changing ownership markers. Authentication tokens, receipts and keys are never saved in world metadata or uploaded to a third-party service. The linked account's ownership is checked again when opening the world.

Plain and add-on Bedrock worlds use the same local Dedicated Server installation in `Bedrock worlds`; server binaries and vanilla assets are downloaded once per instance, not copied into each world. Existing plain Bedrock worlds keep their directories and saves. Each world has its own mutable database and enabled packs. Delivery archives and temporary decoded template copies are removed after creation. Java singleplayer saves are separate and are not converted.

The server stops on disconnect, cancelled startup or normal VFPP/Minecraft shutdown. Shutdown sends `stop` first and waits for saving before terminating a stuck process. Marketplace content is prepared only in the instance's local storage; it is not bundled in the add-on JAR. Scripts and custom content still depend on Dedicated Server and ViaFabricPlusPeaks compatibility.

To diagnose a server startup error, open `Bedrock worlds/bedrock-server.log` in the instance game directory. The Mojang server binary is downloaded on demand and verified by SHA-256.

## Build

Use JDK 25. Put the ViaFabricPlusPeaks 6.12.1 JAR in `libs`, or pass its path to Gradle.

```sh
./gradlew -PviaFabricPlusJar=/path/to/ViaFabricPlusPeaks-6.12.1.jar build
```

On Windows use `gradlew.bat`. The result is `build/libs/bedrock-worlds-0.5.1.jar`.

Marketplace protocol reference: [read-only entitlement request](https://github.com/Daniel-Ric/PlayFab-Purchase-Service/blob/8ff0ecf82fbaeea756c6ccf35b13f930982c1e79/src/services/minecraft.service.js) and [PlayFab Get Items](https://learn.microsoft.com/en-us/rest/api/playfab/economy/catalog/get-items?view=playfab-rest).

## Resolver integration check

Run this check against an installed ViaFabricPlusPeaks JAR with a graphical development environment:

```sh
./gradlew -PviaFabricPlusJar=/path/to/ViaFabricPlusPeaks-6.12.1.jar -I tests/resolver-smoke.gradle runClient
```

The isolated client uses synthetic session data and does not sign in or start a server. It opens Singleplayer → Bedrock Worlds → Create New World → Add-ons, checks the managed server protocol, and verifies the actual mixed-in resolver with Java, maintained Bedrock and isolated Bedrock selected, plus unrelated addresses and stopped-session guards, then exits. Require `RESOLVER RESULT PASS`. Run a normal `clean build` afterward to produce a distributable without the integration entrypoint.

## Local world textures

Managed local worlds also convert vanilla block, item, colormap and matching entity texture paths into the Java server pack. Bedrock PNG/JPEG/TGA images and flipbook animations are handled locally, using the existing server-pack activation and disconnect cleanup. Pack-stack order is retained, and ViaBedrock's own converted assets take precedence. Combined sheep body and wool textures, legacy zombie and husk textures, and the drowned base and outer layer are adapted to the Java model layouts. Bedrock-specific shader effects and custom mob geometry still use the existing ViaBedrock support. Texture-name mapping attribution is recorded in `THIRD_PARTY_NOTICES.md` and included in the JAR.
